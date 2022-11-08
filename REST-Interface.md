With version 2.0.0 of the DASH-IF Conformance Tool we offer a REST interface. Internally, the REST interface uses the Command Line Interface documented [here](https://github.com/Dash-Industry-Forum/DASH-IF-Conformance/wiki/Command-Line-Interface). The basic syntax is as depicted below:

* `http://localhost/DASH-IF-Conformance/Utils/Process_cli.php?url=[insert MPD url here]?[add modules as query parameters]`

For instance, to run `https://dash.akamaized.net/dash264/TestCases/1a/netflix/exMPD_BIP_TC1.mpd` and enable the DASH-IF IOP module run:

* `http://localhost/DASH-IF-Conformance/Utils/Process_cli.php?url=https://dash.akamaized.net/dash264/TestCases/1a/netflix/exMPD_BIP_TC1.mpd?iop=1`

The list of available query parameters/modules corresponds to what is available in the command line interface:

* `--cmaf` : Enable CMAF checking
* `--ctawave`: Enable CTA WAVE checking
* `--hbtv`: Enable HbbTV Checking
* `--dvb`: Enable DVB checking
* `--lowlatency` : Enable DASH-IF IOP Low Latency checking
* `--iop` : Enable DASH-IF IOP checking
* `--dolby` : Enable Dolby checking
* `--segments` : Enable Segment validation
* `--compact` : Provide compact JSON output

The results are provided as a JSON output that looks the following:
````json
{
  "parse_segments": false,
  "source": "https:\/\/dash.akamaized.net\/dash264\/TestCases\/1a\/netflix\/exMPD_BIP_TC1.mpd?iop=1",
  "entries": {
    "MPEG-DASH Common": {
      "verdict": "PASS",
      "BeforeMPD": {
        "verdict": "PASS"
      },
      "MPD": {
        "verdict": "PASS",
        "info": [
          "Schematron output: 0XLink resolving successful\n\n\nMPD validation successful - DASH is valid!\n\n\nSchematron validation successful - DASH is valid!\n\n\n"
        ],
        "test": [
          {
            "spec": "MPEG-DASH",
            "section": "Commmon",
            "test": "Schematron Validation",
            "messages": [
              "XLink resolving succesful",
              "MPD validation succesful",
              "Schematron validation succesful"
            ],
            "state": "PASS"
          }
        ]
      }
    },
    "Stats": {
      "LastWritten": "2022-11-08 02:51:25"
    },
    "verdict": "PASS"
  },
  "verdict": "PASS",
  "enabled_modules": [
    {
      "name": "MPEG-DASH Common"
    }
  ]
}
```` 