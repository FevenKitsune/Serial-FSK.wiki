# Commands:
| Command (Long) | Cmd (Shorthand) | Arguments | Command Description |
|-|-|-|-|
| bitrate | bitr | [bitrate in kbps, float] | Set the transmission bitrate in kbps. Higher values require a higher frequency deviation. |
| echo | echo | [no arguments] | Check if the Serial connection is working. Will return a simple "Hello, world!". |
| frequencydeviation | fqdv | [deviation in KHz, float] | The frequency deviation is equal to the difference between the carrier frequency and mark (or space) frequency. Will error if value is incompatible with the set bitrate. |
| frequency | freq | [frequency in MHz, float] | Sets the carrier frequency. Mark and space frequencies will be spaced around this frequency. |
| help | help | [no arguments] | Shows an on-system help guide, as well as valid values for each parameter. |
| receive | recv | [no arguments] | Waits for an incoming message and prints it to console. Currently not working. |
| repeat | rept | [number of times to repeat, int] [milliseconds between repeats, int] [message to send, String] | Identical to the send command, but allows you to repeat a message with an interval. Useful for testing. |
| receivebandwidth | rxbw | [receive bandwidth in KHz, float] | Sets FSK receiver bandwidth. Adjust to the frequency deviation of a transmitting radio. |
| setcrc | scrc | [0 for off/1 for on, int->bool] | Enable or disable the 16-bit CRC block at the end of an FSK frame. |
| send | send | [message to send, String] | Transmit a message using the parameters set. |
| transmissionpower | txpw | [power in dBm, int] | Adjust the output power of the transmitter. |

# Types used in this reference guide:
| Type | Description | Example |
|-|-|-|
| int | A whole number. | 0, 1, 2, ... |
| float | A number with a decimal. | 4.23, 3.14, ... |
| String | Plain text. | Hello, world! |