# TGAManipulationProject

A C++ command-line image processor focused on low-level RGB/pixel manipulation of `.tga` files, including blending filters, channel transforms, and color operations.

## Project Overview

This project processes uncompressed TGA images at the pixel and channel level through a method-chaining CLI pipeline. It reads raw image headers and pixel data, applies one or more transformations in sequence, and writes the final output image in TGA format.

## Tech Stack

- Language: C++
- Standard: C++11
- Build: `Makefile` + `g++`

## Technical Highlights

- Implemented binary TGA header parsing and pixel stream decoding/encoding
- Built a command-dispatch CLI that supports sequential operation chaining in one run
- Implemented blend/composite filters using normalized per-channel math with rounding
- Added channel-level extraction, additive adjustment, and scaling transforms with clamping
- Added RGB channel recombination from separate image inputs
- Implemented image flipping via full pixel-map reordering

## Command Pipeline Design

The program treats the first input image as the working pixel map, then applies each method in order. This enables multi-step transformations as a single pipeline execution, where each operation mutates the current image state before the next operation runs.

## Supported Operations

- `multiply`: multiplies normalized channel values between two images
- `subtract`: subtracts channels with floor-at-zero behavior
- `overlay`: applies overlay blending formula per channel
- `screen`: applies screen blending formula per channel
- `combine`: builds one RGB output from red/green/blue source images
- `flip`: reverses pixel order to flip image orientation
- `onlyred`, `onlygreen`, `onlyblue`: isolates one channel by copying it into all channels
- `addred`, `addgreen`, `addblue`: adds a constant to one channel with upper clamping
- `scalered`, `scalegreen`, `scaleblue`: scales one channel by a factor with upper clamping

## Core Implementation

- `src/main.cpp`: TGA structs, binary read/write, pixel operations, CLI validation, and operation dispatch
- `Makefile`: project build target and sample task commands

## Lessons Learned

- **Binary image I/O:** reading/writing packed headers and channel bytes safely for a real file format
- **Pixel math fundamentals:** applying blend equations (multiply, screen, overlay) with normalized channels and rounding
- **Channel-level control:** designing deterministic per-channel manipulation with overflow/underflow guards
- **Composable pipelines:** structuring operations so multiple transformations can run in sequence on one image state
