Default configuration
you can store it under
~/.config/asha_manager/config.json
```
{
    "Devices": {
        "Primary": [
            ""
        ],
        "Secondary": [
            ""
        ]
    },
    "global": {
        "Separate_boolean": true,
        "Filter_DFU": true,
        "Max_Devices": 2,
        "Priority_Primary": true
    },
    "GATT": {
        "Allow": true,
        "Volume": {
            "ID": "00e4ca9e-ab14-41e4-8823-f9e70c7e91df",
            "Value": "0xff"
        },
        "Volume_Sec": {
            "ID": "00e4ca9e-ab14-41e4-8823-f9e70c7e91df",
            "Value": "0xff"
        },
        "Trigger": {
            "Boolean": true,
            "Modes": "increment",
            "Duration_s": 0.3
        },
        "Frequency_int": 1,
        "Detect_loss": true,
        "Per_Device_Volume": true
    },
    "DELAY": {
        "RETRY": "R",
        "DEFAULT_RETRY": 0.0,
        "MAX_TIMEOUT": "R",
        "Timeout_qs": "R"
    },
    "Reconnection": {
        "Secondary": {
            "Enabled": true,
            "Mode": "incremental",
            "Initial_Delay": 5.0,
            "Max_Delay": 60.0,
            "Max_Attempts": 10,
            "Backoff_Multiplier": 1.5
        }
    },
    "Connection_Delay": {
        "Enabled": false,
        "Delay_Seconds": 5.0,
        "Only_After_Both": true,
        "Apply_To": "all",
        "Reset_After_Disconnect": true
    },
    "AudioCombiner": {
        "Enabled": true,
        "GTK_UI": false,
        "SINK1": "sink_asha",
        "SINK2": "sink_bt",
        "COMB": "sink_combined",
        "DESC1": "ASHA_Sink",
        "DESC2": "BT_Sink",
        "DESC3": "Combined_Sink",
        "TARGET1": "asha_16450405641617933895",
        "TARGET2": "bluez_output.XX_XX_XX_XX_XX_XX.1",
        "LAT1": 34,
        "LAT2": 0,
        "CHAN1": "both",
        "CHAN2": "both",
        "Auto_Adjust": true,
        "Monitor_Interval": 1.0
    },
    "Blacklist": [
        "AudioStream Adapter DFU",
        "DFU"
    ]
}
```

you can add multiple names in primary or secondary as a dictionary and choose one of them if its connected.

Third audio devices is going to be unnecessary since human only have 2 ears... tell me if you want to have another option that can port full audio to third devices so you guys can listen together.

if using "AudioCombiner" section please use **"pactl list short sinks"** in your terminal to find the connected sink name. Its persistent.
I can try to make it to listen for the pactl subscribe for audio changes and names but that is going to be a hassle and prone to errors so this will be done manually instead. In future, I can try to make it into GUI so everything can be done easily.

This is hard anyway

have fun :D

Make an Issue section call to add an option to disable or enable just for the audio delay section for some niche reasons if you needed

hmm 
there is some connecting patterns when this audiostream adapter is detected within a certain connection gives you guaranteed connection

if you experiencing delays after connection for both devices
try downgrade the libwireplumber wireplumber to 0.5.12 version

please do not update to bluez 5.86 until next update given
https://github.com/bluez/bluez/issues/1896

updates are underway to fix this
be warned that this update will be slightly more intrusive