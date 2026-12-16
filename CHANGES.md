# Changes

## 2.3.1 (2026-12-16)

- README: the requirement is FredKI® Chat 1.2.16 or later (the README still named 1.2.0). No functional changes.

## 2.3.0 (2026-12-16)

- Every chat runs through Moodle. An agent without a Moodle design ("FredKI standard") gets a standard design in
  FredKI® Chat when it is selected (default colours, no logo); administrators can change it there. Blocks that had
  selected such an agent before switch to the standard design the next time the course page is shown.
- The original FredKI® chat window is no longer embedded, so the browser never connects to FredKI® and FredKI® never
  receives the IP address of a user. Privacy metadata and README updated accordingly.
- Needs FredKI® Chat 1.2.16 or later.

## 2.2.4 (2026-12-16)

- Privacy: the metadata now also names the IP address of the user. For agents without a Moodle design the browser
  connects directly to FredKI®, so FredKI® receives the IP address and keeps it with the messages in its chat log
  (180 days by default, set per agent). The README describes both cases (with and without a Moodle design).

## 2.2.3 (2026-12-16)

- "Select FredKI chatbot": the status badge sits above the agent name, so long names use the full card width and wrap between words instead of being cut into pieces. The selected agent is highlighted more clearly; on phones the cards are shown one below the other.

## 2.2.2 (2026-11-13)

- LICENSE file with the full GNU GPL v3 text in the plugin root.
- README: FredKI can be self-hosted for free (https://github.com/lernsteine/FredKI); the hosted service is optional.

## 2.2.1 (2026-10-29)

- Stylesheet reformatted to pass Moodle's stylelint; passes the Moodle plugin CI on Moodle 4.4, 4.5 and 5.0.

## 2.2.0 (2026-10-28)

- Licensed under GNU GPL v3 or later; coding style follows the Moodle coding standard.
- Uses the FredKI connection of local_fredkichat; no own FredKI client and no reading of other plugins' settings.
- Agents per organisation unit are cached, course pages no longer contact FredKI on every view.
- The course field "fredki_orgunit" is created automatically, locked and hidden.
- Selection page checks the capability in the block context of the selected block.
- Diagnostics are limited to site administrators.
- Privacy API declares the data sent to FredKI by embedded original chats.
