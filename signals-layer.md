A signals layer is where words (8-, 16- and 32-bit) that represent application values for sensors (e.g. temperature, humidity, motor speed) and commands (e.g. "set motor position to this"). A MIN-based system will publish (i.e. generate) signals through an API and consume (i.e. subscribe) to signals. Signals are then mapped into MIN frames that carry them.

The signals are defined in a JSON file in a format like this:

  "signals": [
    {
      "handle": "s1",
      "c_type": "uint8_t",
      "update_bit": true,
      "display_name": "Temperature C",
      "definition": "Temp = val * 0.0625"
    },
    {
      "handle": "s2",
      "c_type": "uint16_t",
      "display_name": "Pressure"
    }
  ]

A building tool parses this and generates a C header file for the application to include that allows these signals to be read and written. The signal definition includes not only the C type but also how to display the signal in a human-readable format (this is intended for the building tool to generate a Wireshark dissector in LUA that will translate MIN frames directly into signals).

An update bit can be tagged to a signal. This is a flag that indicates whether the signal has been written since the last time the frame containing is has been sent. This allows event-based consumption of signals, which is particularly useful for commands like "move the motor to this position".

The specific mapping of these signals is also defined in the JSON file:

  "frames": [
    {
      "min_id": "auto",
      "handle": "f1",
      "display_name": "Sensor data",
      "period_ms": 120.0,
      "signals": [
        "s1",
        "s2",
        "s3"
      ]
    },
    {
      "handle": "f3",
      "min_id": 56,
      "display_name": "Button press",
      "period_ms": 250.0,
      "offset_ms": 100.0,
      "force_transmit": "i1",
      "signals": [
        "i1"
      ]
    }
  ]