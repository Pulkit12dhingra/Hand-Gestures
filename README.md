# Hand Gesture Detection Experiment

A small computer-vision experiment that explores detecting a hand within a defined image region. The original project notes describe using colour-range thresholds and an area-ratio check, with the aim of making the detection work across different lighting or colour conditions.

## How to use the experiment

The original notes suggest the following practical guidance:

- Keep the hand fully inside the on-screen region.
- Avoid including the forearm or wrist in that region, because this changes the measured area ratio.
- Be aware that screen brightness and lighting conditions can affect the result.
- The colour thresholds may need adjustment for different skin tones, cameras, and environments.

These points are carried over from the original project notes. They are not a guarantee of robust performance across users or lighting conditions.

## Implementation details

The original README refers to colour-range values and an area-ratio measurement. It does not document the specific algorithm, camera configuration, supported operating systems, or the entry-point script.

Review the source file(s) in the repository to identify the exact dependencies and run command before attempting to execute the project. No unverified installation command is provided here.

## Limitations

This is an early experimental project, not a production-ready hand-tracking or gesture-recognition system. Detection may be sensitive to lighting, camera exposure, background colour, hand position, and threshold settings.

## Project status

Historical learning project; not actively maintained.
