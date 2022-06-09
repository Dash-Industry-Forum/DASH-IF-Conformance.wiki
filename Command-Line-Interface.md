The new version of the DASH-IF Conformance Tools offer a command-line interface that can directly be called via php:

`php Utils/Process_cli.php <url> [options]`

Possible options are:

* `-h`, `--help` : Print help text
* `-c`, `--cmaf` : Enable CMAF checking
* `-w`, `--ctawave`: Enable CTA WAVE checking
* `-H`, `--hhbtv`: Enable HbbTV Checking
* `-D`, `--dvb`: Enable DVB checking
* `-l`, `--lowlatency` : Enable DASH-IF IOP Low Latency checking
* `-i`, `--iop` : Enable DASH-IF IOP checking

The results are provided as a JSON output that looks the following:

````json
````