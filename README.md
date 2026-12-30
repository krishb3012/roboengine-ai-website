# ROBOENGINE AI

**A free, browser-based LEGO SPIKE Prime course mapper and route planner.**

ROBOENGINE AI lets users:
- Enter robotics mat measurements in centimeters.
- Mark a start, goal, obstacles, and mission locations on a grid.
- Enter a manual LEGO parts inventory.
- Generate a simple estimated route and draft SPIKE Prime movement guidance.

## Website

https://krishb3012.github.io/roboengine-ai-website/

The website address will become active after GitHub Pages is enabled for this repository.

## How to use

1. Open the website link above after publication.
2. Enter the mat width and length.
3. Mark the start, goal, obstacles, and mission locations.
4. Add the LEGO parts you actually have.
5. Describe the mission and generate a draft route.

## Important limitations

This is a browser-only prototype. It does not use accounts, email verification, payments, AI image recognition, or a server. Information entered on the page is not uploaded to an account and is not saved after the page is closed or refreshed.

The route finder uses a simple grid search. It does not validate the robot's full dimensions, turning clearance, motor calibration, traction, or physics. Mission markers are visual reminders and are not automatically included as route stops. SPIKE Prime instructions are draft guidance, not an exported executable program. Verify all results and test carefully.

## Privacy and security

This public repository contains only the website frontend. Do not add passwords, API keys, private configuration, account data, or backend files here. Keep the original roboengine-ai repository private.

## Copyright

© 2026 Krish Bhatia. All rights reserved.
