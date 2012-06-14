Battery Status (**_BST**) methods for DVx:


	// Battery status storage

	Name (PBST, Package (0x04)
	{
		Zero,             // 0x00, Battery state
		0xFFFFFFFF,       // 0x01, Battery present rate (mW/mA)
		0xFFFFFFFF,       // 0x02, Battery remaining capacity (mWh/mAh)
		0x2710            // 0x03, Battery present voltage (mV)
	})

	// Return battery status information in PBST

	Method (_BST, 0, NotSerialized)
	{
		If (ECON)		// Embedded controller
		{
			If (^^PCI0.LPCB.EC.MBTS)	// Main battery terminal sense?
			{
				UPBS () // Get battery status information
			}
			Else
			{
				IVBS () // Get placeholder as no battery installed
			}
		}
		Else
		{
			IVBS () // Get placeholder as no Embedded controller
		}

		Return (PBST)
	}

	// Get battery status into PBST

	Method (UPBS, 0, NotSerialized)
	{
		Store (^^PCI0.LPCB.EC.MBST, Index (PBST, Zero))         // 0x00, Battery state
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x0a, RefOf (Local0))  // Current()
		Store (Local0, Index (PBST, One))						// 0x01, Battery present rate
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x0f, RefOf (Local1))  // RemainingCapacity()
		Store (Local1, Index (PBST, 0x02))                      // 0x02, Battery remaining capacity
		^^PCI0.LPCB.EC.SMRD (0x09, 0x16, 0x09, RefOf (Local2))  // Voltage()
		Store (Local2, Index (PBST, 0x03))                      // 0x03, Battery present voltage
	}

	// InValid Battery Status
	// Store placeholder battery status in PBST when no battery installed

	Method (IVBS, 0, NotSerialized)
	{
		Store (Zero, Index (PBST, Zero))        // 0x00, Battery state
		Store (0xFFFFFFFF, Index (PBST, One))   // 0x01, Battery present rate
		Store (0xFFFFFFFF, Index (PBST, 0x02))  // 0x02, Battery remaining capacity
		Store (0x2710, Index (PBST, 0x03))      // 0x03, Battery present voltage (10000)
	}
