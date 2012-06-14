Battery Information Extended (**_BIX**) methods for DVx:

	// Battery information extended (ACPI 4.x/5.x)
	
	Name (PBIX, Package (0x14)
	{
		One,     		// 0x00, Revision //Integer
		One,     		// 0x01, Power Unit //Integer (DWORD)
		0xFFFFFFFF,     // 0x02, Design Capacity //Integer (DWORD)
		0xFFFFFFFF,     // 0x03, Last Full Charge Capacity //Integer (DWORD)
		One,     		// 0x04, Battery Technology //Integer (DWORD)
		0xFFFFFFFF,     // 0x05, Design Voltage //Integer (DWORD)
		0x000000FA,     // 0x06, Design Capacity of Warning //Integer (DWORD)
		0x00000096,     // 0x07, Design Capacity of Low //Integer (DWORD)
		Zero,     		// 0x08, Cycle Count //Integer (DWORD)
		0x00100000,     // 0x09, Measurement Accuracy //Integer (DWORD)
		0xFFFFFFFF,     // 0x0a, Max Sampling Time //Integer (DWORD)
		0xFFFFFFFF,     // 0x0b, Min Sampling Time //Integer (DWORD)
		0xFFFFFFFF,     // 0x0c, Max Averaging Interval //Integer (DWORD)
		0xFFFFFFFF,     // 0x0d, Min Averaging Interval //Integer (DWORD)
		0x0000000A,     // 0x0e, Battery Capacity Granularity 1 //Integer (DWORD)
		0x00000019,     // 0x0f, Battery Capacity Granularity 2 //Integer (DWORD)
		"N/A",          // 0x10, Model Number //String (ASCIIZ)
		"N/A",          // 0x11, Serial Number //String (ASCIIZ)
		"N/A",          // 0x12, Battery Type //String (ASCIIZ)
		"N/A"           // 0x13, OEM Information //String (ASCIIZ)
	})

	// Return battery extended information in PBIX
	
	Method (_BIX, 0, NotSerialized)
	{
		If (ECON)						// Embedded controller
		{
			If (^^PCI0.LPCB.EC.MBTS)	// Main battery terminal sense?
			{
				UPBX () 				// Return battery information
			}
			Else
			{
				IVBX () 				// No battery, return placeholder info
			}
		}
		Else
		{
			IVBX () 					// No Embedded controller, return placeholder info
		}

		Return (PBIX)
	}
	
	// Get and store battery extended information in PBIX
	
	Method (UPBX, 0, NotSerialized)
	{
		Store (Zero, Index (PBIX, Zero))                        // 0x01, Revision
		Store (One, Index (PBIX, One))                        	// 0x01, Power Unit
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x18, RefOf (Local0))  // DesignCapacity() - WORD - unsigned int
		Store (Local0, Index (PBIX, 0x02))                      // 0x02, Design Capacity
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x10, RefOf (Local1))  // FullChargeCapacity() - WORD - unsigned int
		Store (Local1, Index (PBIX, 0x03))                      // 0x03, Last Full Charge Capacity
		Store (One, Index (PBIX, 0x04))                        	// 0x04, Battery technology
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x19, RefOf (Local2))  // DesignVoltage() - WORD - unsigned int
		Store (Local2, Index (PBIX, 0x05))                      // 0x05, Design voltage
		Store (0xFA, Index (PBIX, 0x06))                        // 0x06, Design capacity of warning
		Store (0x96, Index (PBIX, 0x07))                        // 0x07, Design capacity of low
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x17, RefOf (Local0))  // CycleCount() - WORD - unsigned int
		Store (Local0, Index (PBIX, 0x08))                      // 0x08, Cycle Count
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x0c, RefOf (Local0))  // MaxError() - WORD - unsigned int
		Multiply (Local0, 0x1000, Index (PBIX, 0x09))           // 0x09, Measurement Accuracy
		Store (0xFFFFFFFF, Index (PBIX, 0x0a))                  // 0x0a, Max Sampling Time
		Store (0xFFFFFFFF, Index (PBIX, 0x0b))                  // 0x0b, Min Sampling Time
		Store (0x0000EA60, Index (PBIX, 0x0c))                  // 0x0c, Max Averaging Interval
		Store (0x0000EA60, Index (PBIX, 0x0d))                  // 0x0d, Min Averaging Interval
		Store (0x0A, Index (PBIX, 0x0e))                        // 0x0e, Battery capacity gradularity 1
		Store (0x19, Index (PBIX, 0x0f))                        // 0x0f, Battery capacity gradularity 2
		^^PCI0.LPCB.EC.SMRD (0x0B, 0x16, 0x21, RefOf (Local3))  // DeviceName() - BLOCK - string
		Store (Local3, Index (PBIX, 0x10))                      // 0x10, Model number
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x1c, RefOf (Local4))  // SerialNumber() - WORD - unsigned int
		Store (ITOS (ToBCD (Local4)), Index (PBIX, 0x11))       // 0x11, Serial number
		^^PCI0.LPCB.EC.SMRD (0x0B, 0x16, 0x22, RefOf (Local5))  // DeviceChemistry() - BLOCK - string
		Store (Local5, Index (PBIX, 0x12))                      // 0x12, Battery type
		^^PCI0.LPCB.EC.SMRD (0x0B, 0x16, 0x20, RefOf (Local6))  // ManufacturerName() - BLOCK - string
		Store (Local6, Index (PBIX, 0x13))                      // 0x0c, OEM Information
	}
	
	// InValid Battery eXtended Information
	// Store placeholder battery status in PBIX when no battery installed
	
	Method (IVBX, 0, NotSerialized)
	{
		Store (Zero, Index (PBIX, Zero)) 		// 0x00, Revision
		Store (One, Index (PBIX, One)) 			// 0x01, Power Unit
		Store (0xFFFFFFFF, Index (PBIX, 0x02)) 	// 0x02, Design Capacity
		Store (0xFFFFFFFF, Index (PBIX, 0x03)) 	// 0x03, Last Full Charge Capacity
		Store (One, Index (PBIX, 0x04)) 		// 0x04, Battery technology
		Store (0xFFFFFFFF, Index (PBIX, 0x05)) 	// 0x05, Design voltage
		Store (0x000000FA, Index (PBIX, 0x06)) 	// 0x06, Design capacity of warning
		Store (0x00000096, Index (PBIX, 0x07)) 	// 0x07, Design capacity of low
		Store (Zero, Index (PBIX, 0x08)) 		// 0x08, Cycle Count
		Store (0x00100000, Index (PBIX, 0x09)) 	// 0x09, Measurement Accuracy
		Store (0xFFFFFFFF, Index (PBIX, 0x0a)) 	// 0x0a, Max Sampling Time
		Store (0xFFFFFFFF, Index (PBIX, 0x0b)) 	// 0x0b, Min Sampling Time
		Store (0x0000EA60, Index (PBIX, 0x0c)) 	// 0x0c, Max Averaging Interval
		Store (0x0000EA60, Index (PBIX, 0x0d)) 	// 0x0d, Min Averaging Interval
		Store (0x0000000A, Index (PBIX, 0x0e)) 	// 0x0e, Battery capacity gradularity 1
		Store (0x00000019, Index (PBIX, 0x0f)) 	// 0x0f, Battery capacity gradularity 2
		Store ("N/A", Index (PBIX, 0x10))      	// 0x10, Model number
		Store ("N/A", Index (PBIX, 0x11))      	// 0x11, Serial number
		Store ("N/A", Index (PBIX, 0x12))      	// 0x12, Battery type
		Store ("N/A", Index (PBIX, 0x13))      	// 0x0c, OEM Information
	}