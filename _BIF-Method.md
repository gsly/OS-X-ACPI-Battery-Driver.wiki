Battery Information (**_BIF**) DVx methods:

	// Battery information storage
	
	Name (PBIF, Package (0x0D)
	{
		One,			// 0x00, Power Unit (0=mWh/mW, 1=mAh/mA)
		0xFFFFFFFF,		// 0x01, Design Capacity (mWh/mAh)
		0xFFFFFFFF,		// 0x02, Last Full Charge Capacity (mWh/mAh)
		One,      		// 0x03, Battery technology (0=Primary-Non-Recharge,1=Secondry-rechange)
		0xFFFFFFFF,		// 0x04, Design voltage (mV)
		0x000000FA,		// 0x05, Design capacity of warning (mWh/mAh)
		0x00000096,		// 0x06, Design capacity of low (mWh/mAh)
		0x0000000A,		// 0x07, Battery capacity gradularity 1 (mWh/mAh)
		0x00000019,		// 0x08, Battery capacity gradularity 2 (mWh/mAh)
		"N/A",			// 0x09, Model number
		"N/A",			// 0x0a, Serial number
		"N/A",			// 0x0b, Battery type
		"N/A"			// 0x0c, OEM Information
	})

	// Return battery information in PBIF
	
	Method (_BIF, 0, NotSerialized)
	{
		If (ECON)						// Embedded controller
		{
			If (^^PCI0.LPCB.EC.MBTS)	// Main battery terminal sense?
			{
				UPBI () 				// Return battery information
			}
			Else
			{
				IVBI () 				// No battery, return placeholder info
			}
		}
		Else
		{
			IVBI () 					// No Embedded controller, return placeholder info
		}

		Return (PBIF)
	}
	
	// Get and store battery information in PBIF
	
	Method (UPBI, 0, NotSerialized)
	{
		Store (One, Index (PBIF, Zero))                        	// 0x00, Power Unit
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x18, RefOf (Local0))  // DesignCapacity() - WORD - unsigned int
		Store (Local0, Index (PBIF, One))                      	// 0x01, Design Capacity
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x10, RefOf (Local1))  // FullChargeCapacity() - WORD - unsigned int
		Store (Local1, Index (PBIF, 0x02))                      // 0x02, Last Full Charge Capacity
		Store (One, Index (PBIF, 0x03))                        	// 0x03, Battery technology
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x19, RefOf (Local2))  // DesignVoltage() - WORD - unsigned int
		Store (Local2, Index (PBIF, 0x04))                      // 0x04, Design voltage
		Store (0xFA, Index (PBIF, 0x05))                        // 0x05, Design capacity of warning
		Store (0x96, Index (PBIF, 0x06))                        // 0x06, Design capacity of low
		Store (0x0A, Index (PBIF, 0x07))                        // 0x07, Battery capacity gradularity 1
		Store (0x19, Index (PBIF, 0x08))                        // 0x08, Battery capacity gradularity 2
		^^PCI0.LPCB.EC.SMRD (0x0B, 0x16, 0x21, RefOf (Local3))  // DeviceName() - BLOCK - string
		Store (Local3, Index (PBIF, 0x09))                      // 0x09, Model number
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x1c, RefOf (Local4))  // SerialNumber() - WORD - unsigned int
		Store (ITOS (ToBCD (Local4)), Index (PBIF, 0x0a))       // 0x0a, Serial number
		^^PCI0.LPCB.EC.SMRD (0x0B, 0x16, 0x22, RefOf (Local5))  // DeviceChemistry() - BLOCK - string
		Store (Local5, Index (PBIF, 0x0b))                      // 0x0b, Battery type
		^^PCI0.LPCB.EC.SMRD (0x0B, 0x16, 0x20, RefOf (Local6))  // ManufacturerName() - BLOCK - string
		Store (Local6, Index (PBIF, 0x0c))                      // 0x0c, OEM Information
	}
	
	// InValid Battery Information
	// Store placeholder battery information in PBIF when no battery installed
	
	Method (IVBI, 0, NotSerialized)
	{
		Store (One, Index (PBIF, Zero))  		// 0x00, Power Unit
		Store (0xFFFFFFFF, Index (PBIF, One))   // 0x01, Design Capacity
		Store (0xFFFFFFFF, Index (PBIF, 0x02))  // 0x02, Last Full Charge Capacity
		Store (One, Index (PBIF, 0x03))  		// 0x03, Battery technology
		Store (0xFFFFFFFF, Index (PBIF, 0x04))  // 0x04, Design voltage
		Store (0x000000FA, Index (PBIF, 0x05))  // 0x05, Design capacity of warning
		Store (0x00000096, Index (PBIF, 0x06))  // 0x06, Design capacity of low
		Store (0x0000000A, Index (PBIF, 0x07))  // 0x07, Battery capacity gradularity 1
		Store (0x00000019, Index (PBIF, 0x08))  // 0x08, Battery capacity gradularity 2
		Store ("N/A", Index (PBIF, 0x09))       // 0x09, Model number
		Store ("N/A", Index (PBIF, 0x0A))       // 0x0a, Serial number
		Store ("N/A", Index (PBIF, 0x0B))       // 0x0b, Battery type
		Store ("N/A", Index (PBIF, 0x0C))       // 0x0c, OEM Information
	}