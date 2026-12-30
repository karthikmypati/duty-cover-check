# Duty Cover Check

Identify gaps in incident response staffing within a required shift. Clip and merge overlapping on-call intervals, expressed in minutes from midnight.

Use synthetic or approved local data. Keep real logs, identifiers and credentials out of version control. This is a focused review aid, and its results require human verification.

## Run locally

Use Python 3.11 or newer. All dependencies are in the standard library.

~~~sh
python main.py
python main.py example.json
python test_main.py
~~~

Copy the sample to a file outside this repository to try your own values. Pass its path to the program or use `python main.py -` to read JSON from standard input. The program writes its result to standard output. It makes no network calls.

## Example input

~~~json
{
  "shift": [
    480,
    900
  ],
  "cover": [
    [
      450,
      600
    ],
    [
      590,
      660
    ],
    [
      700,
      850
    ]
  ]
}
~~~

## Expected output

~~~json
[
  [
    660,
    700
  ],
  [
    850,
    900
  ]
]
~~~

## Second case

For this input

~~~json
{
  "shift": [
    1,
    6
  ],
  "cover": [
    [
      0,
      8
    ]
  ]
}
~~~

the result is

~~~json
[]
~~~

## Reuse

Import `analyze` from `main.py` to call the same logic on a decoded JSON value. Match the field names, types and units in the examples. The tests check both cases above. The examples use illustrative data.
