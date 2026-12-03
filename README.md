# cwcheatsheet

A quick cheat sheet for CW (Morse code) in ham radio.

## Letters

| Letter | Code | Letter | Code | Letter | Code |
|--------|------|--------|------|--------|------|
| A | `.-` | J | `.---` | S | `...` |
| B | `-...` | K | `-.-` | T | `-` |
| C | `-.-.` | L | `.-..` | U | `..-` |
| D | `-..` | M | `--` | V | `...-` |
| E | `.` | N | `-.` | W | `.--` |
| F | `..-.` | O | `---` | X | `-..-` |
| G | `--.` | P | `.--.` | Y | `-.--` |
| H | `....` | Q | `--.-` | Z | `--..` |
| I | `..` | R | `.-.` | | |

## Numbers

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| `.----` | `..---` | `...--` | `....-` | `.....` |

| 6 | 7 | 8 | 9 | 0 |
|---|---|---|---|---|
| `-....` | `--...` | `---..` | `----.` | `-----` |

## Punctuation

| Sign | Code |
|------|------|
| . (period) | `.-.-.-` |
| , (comma) | `--..--` |
| ? | `..--..` |
| / | `-..-.` |
| = (BT) | `-...-` |

## Prosigns

| Prosign | Code | Meaning |
|---------|------|---------|
| AR | `.-.-.` | End of message |
| SK | `...-.-` | End of contact |
| BT | `-...-` | Break, new paragraph |
| KN | `-.--.` | Go ahead, only the station called |
| K | `-.-` | Go ahead, anyone |
| AS | `.-...` | Wait |
| SOS | `...---...` | Distress |

## Q codes

| Code | Question | Answer |
|------|----------|--------|
| QRL | Is the frequency in use? | The frequency is in use |
| QRM | Do you have interference? | I have interference |
| QRN | Do you have static noise? | I have static noise |
| QRO | Shall I increase power? | Increase power |
| QRP | Shall I decrease power? | Decrease power |
| QRS | Shall I send slower? | Send slower |
| QRQ | Shall I send faster? | Send faster |
| QRT | Shall I stop sending? | I stop sending |
| QRV | Are you ready? | I am ready |
| QRZ | Who is calling me? | You are called by ... |
| QSB | Does my signal fade? | Your signal fades |
| QSL | Can you confirm? | I confirm |
| QSO | Can you talk with ... directly? | A radio contact |
| QSY | Shall I change frequency? | Change frequency |
| QTH | What is your location? | My location is ... |

## Common abbreviations

| Abbr | Meaning | Abbr | Meaning |
|------|---------|------|---------|
| CQ | Call to any station | DE | From |
| 73 | Best regards | 88 | Love and kisses |
| TU | Thank you | GM / GA / GE | Good morning / afternoon / evening |
| RST | Signal report | OP | Operator |
| FB | Fine business (good) | HI | Laughter |
| ES | And | UR | Your / you are |
| RIG | Radio | ANT | Antenna |
| WX | Weather | PWR | Power |
| AGN | Again | PSE | Please |
| CUL | See you later | GL | Good luck |

## Typical contact

```
CQ CQ CQ DE SP1ABC SP1ABC K
SP1ABC DE DL2XYZ DL2XYZ KN
DL2XYZ DE SP1ABC GM TU FOR CALL UR RST 599 599 NAME MICHAL QTH WARSAW BT HW? DL2XYZ DE SP1ABC KN
SP1ABC DE DL2XYZ R TU MICHAL UR RST 579 NAME HANS QTH BERLIN 73 SK SP1ABC DE DL2XYZ
```

## Timing rules

- 1 dash = 3 dots
- Gap inside a letter = 1 dot
- Gap between letters = 3 dots
- Gap between words = 7 dots
- Speed in WPM: dot length in ms = 1200 / WPM
