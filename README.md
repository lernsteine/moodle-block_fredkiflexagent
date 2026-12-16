# FredKI Flex Agent (block_fredkiflexagent)

Course block that lets teachers choose which **FredKI** agent is available as a chat in their course.

The plugin itself is free software under the GNU GPL v3 or later.

FredKI is free and open-source software (GNU GPL v3). You can run your own FredKI server
without payment and without functional limits: https://github.com/lernsteine/FredKI.
lernsteine.com additionally offers FredKI as an optional hosted service; it is not required.
The plugin works the same with both.

Requires the plugin **FredKI Chat** (`local_fredkichat`), which holds the FredKI connection and the chat designs.

## How it works

1. On installation the plugin creates the course custom field **FredKI organisation unit** (`fredki_orgunit`).
   The field is locked and hidden, so only managers and administrators can set it.
2. An administrator enters the name of a FredKI folder in this field for each course.
3. Teachers add the block and choose one of the agents stored in that FredKI folder:
   - **Custom design** – the agent has a design in FredKI Chat and opens in the Moodle-styled chat.
   - **FredKI standard** – the agent has no Moodle design and opens in the original FredKI chat.
   - **Unavailable** – public access is not enabled for the agent in FredKI.
4. Participants of the course see a floating chat button.

The list of agents per organisation unit is cached for 10 minutes. The selection page always loads the current state.
When a chat is opened, FredKI Chat checks that the user can access the course and that the block has selected this agent.

## Diagnostics

Administrators find a diagnostics page on the selection page. It shows the course field, the FredKI folders and the agents
offered to the course. Credentials and tokens are never shown.

## Requirements

- Moodle 4.4 or later
- local_fredkichat 1.2.16 or later
- A FredKI server (self-hosted or hosted, see above)

## Privacy

The block itself stores no personal data in Moodle and sends none itself.

Since version 2.3.0 every chat runs through Moodle: an agent without a Moodle design ("FredKI standard") gets a
standard design in FredKI® Chat (`local_fredkichat`) when it is selected. The browser only talks to Moodle, and
Moodle sends the messages to FredKI® (`stream.php` in `local_fredkichat`). FredKI® therefore only sees the IP
address of the Moodle server, never the IP address of a user. Name, e-mail address and Moodle user id are not
transmitted. Blocks that had selected an agent without a design before switch to the standard design the next time
the course page is shown. The original FredKI® chat window is no longer embedded.

FredKI® keeps the messages in its chat log: 180 days by default, set per agent in FredKI®.

## License

2026 lernsteine.com – GNU GPL v3 or later.
