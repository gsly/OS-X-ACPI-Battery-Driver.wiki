Due to stricter ACPI Machine Language (AML) parsing in the AppleACPIPlatform.kext in 10.7 Lion, it appears that any registers in the **EC** operation region (address space) must be accessed with 8-bit (byte) references. On my DV8, the SMBus that talks to the SBS is wired into the **EC** and therefore we must access these registers with 8-bit references even though the SMBus standard does provide for 16-bit (Word) access, etc.

The HP DSDT uses two methods under the EC device to read and write the SMBus, **SMRD()** and **SMWR()**. I re-wrote the parts of these methods that did Word and Block (string) I/O to do the same thing via bytes so that the AppleACPIPlatform AML parser would not throw an exception. The first thing we need is a new big-old-ugly field definition for accessing the 32 bytes (256 bits) of SMBus data registers. We need to know the offset of these registers, so looking at the Field definition for EmbeddedController operation region we see:

	// Embedded controller I/O Registers
	// SMBus mapped at offset 0x00

	OperationRegion (ERAM, EmbeddedControl, Zero, 0xFF)
	Field (ERAM, ByteAcc, Lock, Preserve)
	{
			SMPR,   8,                                // SMBus Protocol Register
			SMST,   8,                                // SMBus Status Register
			SMAD,   8,                                // SMBus Address Register
			SMCM,   8,                                // SMBus Command Register
			SMD0,   256,                              // SMBus Data Register[0-31] ( 32 byte buffer)
			BCNT,   8,                                // SMBus Block Count Register
			SMAA,   8,                                // SMBus Alarm Address Register
			SAD0,   8,                                // SMBus Alarm Data Register[0]
			SAD1,   8,                                // SMBus Alarm Data Register[1]
			...
		

So we can see the SMBus Data Register starts at offset **0x04**, so under the **EC** device add a new Field definition to access the 32 bytes in 8-bit chunks:

	// Define 8-bit fields for accessing SMBus data registers [0-31]

	Field (ERAM, ByteAcc, Lock, Preserve)
	{
			Offset (0x04),
			SM00,   8,
			SM01,   8,
			SM02,   8,
			SM03,   8,
			SM04,   8,
			SM05,   8,
			SM06,   8,
			SM07,   8,
			SM08,   8,
			SM09,   8,
			SM10,   8,
			SM11,   8,
			SM12,   8,
			SM13,   8,
			SM14,   8,
			SM15,   8,
			SM16,   8,
			SM17,   8,
			SM18,   8,
			SM19,   8,
			SM20,   8,
			SM21,   8,
			SM22,   8,
			SM23,   8,
			SM24,   8,
			SM25,   8,
			SM26,   8,
			SM27,   8,
			SM28,   8,
			SM29,   8,
			SM30,   8,
			SM31,   8
	}


Ya, its ugly, but it works. I'm sure this can be done using an index into the field but I need to research this more. Also under the EC device, replace the **SMRD()** and **SMWR()** methods with these:

	// SMBus Read
	// See ACPI Spec, section "12.9 SMBus Host Controller Interface via Embedded Controller"
	//
	// Arg0 = Protocol to use
	// Arg1 = Slave address to read from
	// Arg2 = Command to send to slave
	// Arg3 = Return data pointer
	//
	// Returns SMBus status (although no caller is checking the status for other than kIOSMBusStatusOK :(

	Method (SMRD, 4, NotSerialized)
	{
			If (LNot (ECON))
			{
					Return (0x17)                       // No embedded controller! (kIOSMBusStatusDeviceAccessDenied)
			}

			If (LNotEqual (Arg0, 0x07))              	// kIOSMBusProtocolReadByte
			{
					If (LNotEqual (Arg0, 0x09))      	// kIOSMBusProtocolReadWord
					{
							If (LNotEqual (Arg0, 0x0B)) // kIOSMBusProtocolReadBlock
							{
									Return (0x19)       // kIOSMBusStatusHostUnsupportedProtocol
							}
					}
			}
			
			Acquire (MUT0, 0xFFFF)                    		// Lock SMBus
			Store (0x04, Local0)                            // Try 3 times
			While (LGreater (Local0, One))
			{
					And (SMST, 0x40, SMST)                  // Clear status (Don't clear Alarm bit!)
					Store (Arg2, SMCM)                      // Command
					Store (Arg1, SMAD)                      // Address
					Store (Arg0, SMPR)                      // Protocol
					Store (Zero, Local3)                    // Timeout counter
					While (LNot (And (SMST, 0xBF, Local1))) // Is command done? (not Alarm!)
					{
							Sleep (0x02)                    // nope, nap
							Increment (Local3)              // count nap
							If (LEqual (Local3, 0x32))      // count = 50?
							{
									And (SMST, 0x40, SMST)  // Send command again!
									Store (Arg2, SMCM)
									Store (Arg1, SMAD)
									Store (Arg0, SMPR)
									Store (Zero, Local3)    // reset counter
							}
					}

					If (LEqual (Local1, 0x80))              // Is command DONE?
					{
							Store (Zero, Local0)            // Yup, exit retry loop
					}
					Else
					{
							Decrement (Local0)              // Nope, another round please!
					}
			}
			
			If (Local0)                                     // After 3 attempts, something is FUBAR
			{
					Store (And (Local1, 0x1F), Local0)      // Return SMBus status error
			}
			Else                                            // Command worked, return data
			{
					If (LEqual (Arg0, 0x07))                // kIOSMBusProtocolReadByte
					{
							Store (SM00, Arg3)              // Byte Output
					}

					If (LEqual (Arg0, 0x09))                // kIOSMBusProtocolReadWord
					{
							Store (SM00, Local4)            	// Low byte (Word)
							Store (SM01, Local5)            	// High byte (Word)
							ShiftLeft (Local5, 0x08, Local5)    // Move high byte into place
							Or (Local4, Local5, Local6)         // Add low byte
							Store (Local6, Arg3)                // Return word
					}

					If (LEqual (Arg0, 0x0B))                // kIOSMBusProtocolReadBlock
					{
							Store (And (BCNT, 0x1F) , Local3)         // Get block count of data (bits0-4 or 01xf)
							Increment (Local3)                        // Add one to data count (for '\0')
							Store (Buffer (Local3) { "" }, Local4)    // Create an empty buffer of data count + 1
							Decrement (Local3)                        // Size of data
							Store (Zero, Local5)                      // Index into buffer

							While (LGreater (Local3, Local5))         // More data to copy?
							{
									If (LEqual (Local5, 0x00)) { Store (SM00, Local6) }      // Get byte of data using index
									If (LEqual (Local5, 0x01)) { Store (SM01, Local6) }
									If (LEqual (Local5, 0x02)) { Store (SM02, Local6) }
									If (LEqual (Local5, 0x03)) { Store (SM03, Local6) }
									If (LEqual (Local5, 0x04)) { Store (SM04, Local6) }
									If (LEqual (Local5, 0x05)) { Store (SM05, Local6) }
									If (LEqual (Local5, 0x06)) { Store (SM06, Local6) }
									If (LEqual (Local5, 0x07)) { Store (SM07, Local6) }
									If (LEqual (Local5, 0x08)) { Store (SM08, Local6) }
									If (LEqual (Local5, 0x09)) { Store (SM09, Local6) }
									
									If (LEqual (Local5, 0x0A)) { Store (SM10, Local6) }
									If (LEqual (Local5, 0x0B)) { Store (SM11, Local6) }
									If (LEqual (Local5, 0x0C)) { Store (SM12, Local6) }
									If (LEqual (Local5, 0x0D)) { Store (SM13, Local6) }
									If (LEqual (Local5, 0x0E)) { Store (SM14, Local6) }
									If (LEqual (Local5, 0x0F)) { Store (SM15, Local6) }
									If (LEqual (Local5, 0x10)) { Store (SM16, Local6) }
									If (LEqual (Local5, 0x11)) { Store (SM17, Local6) }
									If (LEqual (Local5, 0x12)) { Store (SM18, Local6) }
									If (LEqual (Local5, 0x13)) { Store (SM19, Local6) }
									
									If (LEqual (Local5, 0x14)) { Store (SM20, Local6) }
									If (LEqual (Local5, 0x15)) { Store (SM21, Local6) }
									If (LEqual (Local5, 0x16)) { Store (SM22, Local6) }
									If (LEqual (Local5, 0x17)) { Store (SM23, Local6) }
									If (LEqual (Local5, 0x18)) { Store (SM24, Local6) }
									If (LEqual (Local5, 0x19)) { Store (SM25, Local6) }
									If (LEqual (Local5, 0x1A)) { Store (SM26, Local6) }
									If (LEqual (Local5, 0x1B)) { Store (SM27, Local6) }
									If (LEqual (Local5, 0x1C)) { Store (SM28, Local6) }
									If (LEqual (Local5, 0x1D)) { Store (SM29, Local6) }
									
									If (LEqual (Local5, 0x1E)) { Store (SM30, Local6) }
									If (LEqual (Local5, 0x1F)) { Store (SM31, Local6) }
									
									PBFE (Local4, Local5, Local6)   // Store byte in buffer
									Increment (Local5)              // Next!
							}

							PBFE (Local4, Local5, Zero)              // Finish buffer with '\0' or 0x00
							Store (Local4, Arg3)                     // Return buffer/block
					}
			}

			Release (MUT0)    // Release SMBus lock
			Return (Local0)  // Return 0 (OK)
	}

	// SMBus Write
	// See ACPI Spec, section "12.9 SMBus Host Controller Interface via Embedded Controller"
	//
	// Arg0 = Protocol to use
	// Arg1 = Slave address to write to
	// Arg2 = Command to send to slave
	// Arg3 = Pointer to data to write

	Method (SMWR, 4, NotSerialized)
	{
			If (LNot (ECON))
			{
					Return (0x17)   // No embedded controller! (kIOSMBusStatusDeviceAccessDenied)
			}

			If (LNotEqual (Arg0, 0x06))                     // kIOSMBusProtocolWriteByte
			{
					If (LNotEqual (Arg0, 0x08))             // kIOSMBusProtocolWriteWord
					{
							If (LNotEqual (Arg0, 0x0A))		// kIOSMBusProtocolWriteBlock
							{
									Return (0x19)           // kIOSMBusStatusHostUnsupportedProtocol
							}
					}
			}

			Acquire (MUT0, 0xFFFF)                          // Lock SMBus
			Store (0x04, Local0)                            // 3 tries
			While (LGreater (Local0, One))
			{
					If (LEqual (Arg0, 0x06))
					{
							Store (Arg3, SM00)              // Byte to write
					}

					If (LEqual (Arg0, 0x08))                          
					{
							Store (Arg3, Local6)            	// Word to write
							And (Local6, 0xFF, Local4)        	// Low byte
							ShiftRight (Local6, 0x08, Local5) 	// High byte
							Store (Local4, SM00)                // Low byte (Word)
							Store (Local5, SM01)                // High byte (Word)
					}

					If (LEqual (Arg0, 0x0A))
					{
							Store (SizeOf (Arg3), Local3)      	// Get buffer/block/string size
							And (Local3, 0x1F, Local3)          // Limit to 32 bytes!
							Store (Arg3, Local4)                // Buffer/block/string pointer
							Store (Zero, Local5)                // Index into buffer
							
							While (LGreater (Local3, Local5))   // More data to copy?
							{
									GBFE (Local4, Local5, RefOf (Local6))   // Get byte from buffer
									
									If (LEqual (Local5, 0x00)) { Store (Local6, SM00) } // Write byte of data using index
									If (LEqual (Local5, 0x01)) { Store (Local6, SM01) }
									If (LEqual (Local5, 0x02)) { Store (Local6, SM02) }
									If (LEqual (Local5, 0x03)) { Store (Local6, SM03) }
									If (LEqual (Local5, 0x04)) { Store (Local6, SM04) }
									If (LEqual (Local5, 0x05)) { Store (Local6, SM05) }
									If (LEqual (Local5, 0x06)) { Store (Local6, SM06) }
									If (LEqual (Local5, 0x07)) { Store (Local6, SM07) }
									If (LEqual (Local5, 0x08)) { Store (Local6, SM08) }
									If (LEqual (Local5, 0x09)) { Store (Local6, SM09) }
									
									If (LEqual (Local5, 0x0A)) { Store (Local6, SM10) }
									If (LEqual (Local5, 0x0B)) { Store (Local6, SM11) }
									If (LEqual (Local5, 0x0C)) { Store (Local6, SM12) }
									If (LEqual (Local5, 0x0D)) { Store (Local6, SM13) }
									If (LEqual (Local5, 0x0E)) { Store (Local6, SM14) }
									If (LEqual (Local5, 0x0F)) { Store (Local6, SM15) }
									If (LEqual (Local5, 0x10)) { Store (Local6, SM16) }
									If (LEqual (Local5, 0x11)) { Store (Local6, SM17) }
									If (LEqual (Local5, 0x12)) { Store (Local6, SM18) }
									If (LEqual (Local5, 0x13)) { Store (Local6, SM19) }
									
									If (LEqual (Local5, 0x14)) { Store (Local6, SM20) }
									If (LEqual (Local5, 0x15)) { Store (Local6, SM21) }
									If (LEqual (Local5, 0x16)) { Store (Local6, SM22) }
									If (LEqual (Local5, 0x17)) { Store (Local6, SM23) }
									If (LEqual (Local5, 0x18)) { Store (Local6, SM24) }
									If (LEqual (Local5, 0x19)) { Store (Local6, SM25) }
									If (LEqual (Local5, 0x1A)) { Store (Local6, SM26) }
									If (LEqual (Local5, 0x1B)) { Store (Local6, SM27) }
									If (LEqual (Local5, 0x1C)) { Store (Local6, SM28) }
									If (LEqual (Local5, 0x1D)) { Store (Local6, SM29) }
									
									If (LEqual (Local5, 0x1E)) { Store (Local6, SM30) }
									If (LEqual (Local5, 0x1F)) { Store (Local6, SM31) }
									
									Increment (Local5)                  // Next!
							}
							Store (And (Local3, 0x1F), BCNT)        	// Store block count (limit to 32!)
					}

					And (SMST, 0x40, SMST)                            	// Don't clear Alarm bit!
					Store (Arg2, SMCM)                                	// Command
					Store (Arg1, SMAD)                                	// Address
					Store (Arg0, SMPR)                                	// Protocol
					Store (Zero, Local3)                              	// timeout counter
					While (LNot (And (SMST, 0xBF, Local1))) 			// Is command done? (not Alarm!)
					{
							Sleep (0x02)                                // nap
							Increment (Local3)                          // count
							If (LEqual (Local3, 0x32))                	// count = 50?
							{
									And (SMST, 0x40, SMST)            	// Send command again!
									Store (Arg2, SMCM)
									Store (Arg1, SMAD)
									Store (Arg0, SMPR)
									Store (Zero, Local3)
							}
					}

					If (LEqual (Local1, 0x80))                      // Command DONE?
					{
							Store (Zero, Local0)                    // Yup, exit retry loop
					}
					Else
					{
							Decrement (Local0)                      // Another round!
					}
			}

			If (Local0)                                             // If we tried 3 times, FUBAR!
			{
					Store (And (Local1, 0x1F), Local0)        		// Return error
			}

			Release (MUT0)    // Release SMBus lock
			Return (Local0)  // Return 0 (OK)
	}

