# Voluntify: Interactive Map and AI Integrated Volunteer Platform

Voluntify helps community organizers recruit volunteers by role and helps volunteers find nearby activities that fit their skills and schedules. The project addresses **Case 2: Stronger Communities and Everyday Services** at STACK 2026.

## Semifinal prototype

The Figma prototype illustrates the organizer and volunteer views with fictional activities and scripted AI replies.

[View the Figma prototype and architecture](https://www.figma.com/design/HJ2DFwx7ax0MmKMRq5xha8)

## How it works

1. An organizer describes an activity. The assistant drafts a listing with separate roles and quotas for the organizer to review and publish.
2. A volunteer finds the activity on the map, checks the duties and open slots, and applies for a role.
3. The organizer reviews applications and confirms attendance after the activity. Confirmed contributions appear in the volunteer's profile.

## Planned Final MVP

The first build will focus on a single pilot area. The planned stack is a React and TypeScript frontend, a Go API, PostgreSQL with PostGIS, and a styled basemap from the Google Maps JavaScript API. The map will show activity locations and open slots from Voluntify’s database. The demo will use the Dynamic Maps monthly free allowance. Google Maps requires an API key and a billing-enabled project.


Gemini will help prepare activity drafts and turn volunteer requests into search filters. Organizers will review the drafts and decide whom to accept. Manual forms and search will support the same workflow.

Setup instructions and demo access will be documented with the runnable build.

## AI assistance

The team used Codex and Google Antigravity as coding-agent harnesses during development, with additional support from ChatGPT and Gemini. ChatGPT and Codex also helped draft and revise the proposal. Codex helped prepare and revise the architecture diagram in Figma. Imagen-generated concept images provided visual references for the Figma mockups. For the Semifinal explanatory video, Google Antigravity assisted with building and rendering the Remotion motion composition and FFmpeg audio/video assembly.

## License

[MIT](LICENSE)