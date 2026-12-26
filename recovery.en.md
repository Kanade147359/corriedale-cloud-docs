# Recovery of an image rendering service

[日本語](recovery.md) · **English** · [简体中文](recovery.zh-CN.md)

## Single-host measurements

An earlier development build ran three Agents on one host. We registered a Mandelbrot rendering application once, stopped the Agent running it, and tested two recovery paths — restarting on the same node and transferring the work to a standby node.

| Recovery target | Failure detected | Work recovered | HTTP interruption |
| --- | ---: | ---: | ---: |
| Same node | 3.843 s | 14.294 s | 14.309 s |
| Standby node | 3.257 s | 12.868 s | 12.883 s |

All three generations, including the initial run, returned the same BMP image. The test granted permission to retrieve the image separately for each generation. Each scenario ran once, so the results do not guarantee recovery in about 13 seconds.

The new execution took over the rendering task. It did not inherit memory or intermediate computation state from the stopped process.

A separate RC6 test added a third Agent to an authenticated setup so that departures could be observed in the Console. At the time of this report, only the build and supporting tests had been confirmed. Three processes on one host share physical resources and cannot be counted as three machines' worth of capacity.

## Interpreting the measurements

On the standby node, 9.611 seconds elapsed between failure detection and Work recovery. HTTP responses resumed 15 milliseconds later. All three columns measure from the same failure, so do not add them together. The test did not time the individual steps between detection and Work recovery.

[Documentation index](README.en.md)
