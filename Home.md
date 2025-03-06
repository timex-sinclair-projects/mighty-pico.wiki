Preliminary Marketing Specification For The Second Generation TS2068 Peripheral Hardware

General Requirements:
    • Board to be compatible with current expander board
    • Provide 512K of flash and SRAM storage
    • Pico storage and video on one PCB
    • Communications channel between Picos if more than one is used
    • Pico(s) able to directly monitor the full 16 bit address bus, 8 bit data bus and sufficient Z80/TS2068 control signals.
    • Pico to manage TS2068 reset
    • Allow RST8 functionality
    • Provision for a wifi module (aspirational)
    • Provision for a serial port
        ◦ Selectable baud rates to be available

Pico Video Requirements
    • Provide all standard TS2068 video modes
    • Provide ULA Plus
    • Provide a Timex-like 32 and 64 columns mode that is internal to the Pico (does not rely on reading/writing to Timex memory)
    • Provide 80 column terminal mode
    • Provide 640x480 8 bit bit mapped graphics mode (may delay fro initial shipment)
    • Provide Kempston joystick interface
    • Use DVI output (aspirational)

Pico Mass Storage Requirements
    • Provide current file functionality
    • Provide direct access to the SD card
    • Handle Flash/SDRAM mapping as in current design
    • Provide ability for the Pico to directly read and write to SRAM and Flash memory