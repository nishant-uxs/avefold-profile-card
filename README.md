# AveFold Software Engineer Practical Assignment

## Run the profile card

Double-click `index.html` to open it in a browser. All styles, scripts, and illustrations are embedded in that file. The page runs locally without a server, installation, or internet connection.

## Demonstrate the features

1. Show the profile for Nishant Agarwal, Web3 Blockchain Developer Intern, and the three technical skills listed on the card: Solidity, Rust, and Hardhat.
2. Resize the browser to a phone width. The skills wrap when needed, and screens up to 650 px tall use a shorter cover and tighter vertical spacing.
3. Use the theme button to switch between light and dark, then reload to demonstrate that the selection persists where browser storage is available. On the first visit, the page uses the system color preference.
4. Select **Copy profile**, then paste into a text editor to see the name, role, and skills. If the browser blocks automatic copying, the page selects the text and displays manual copy instructions.

## Architecture

The browser loads `index.html` directly. The file contains the profile markup, CSS, JavaScript, and inline illustrations. The two interactive features use browser APIs and run entirely on the device.

| Component | Responsibility |
| --- | --- |
| HTML | Defines the name, role, skills, and controls. The copy feature reads the profile directly from these elements. |
| CSS | Centers the card, wraps the skill badges, and uses a compact layout at viewport heights of 650 px or less. Theme variables set the colors, and the `.dark` class switches to the dark palette. |
| Theme JavaScript | Reads the saved preference or the system default. Updates the root class and the toggle’s `aria-pressed` state together. |
| Copy JavaScript | Builds plain text from the displayed profile and attempts to write it to the clipboard. If copying fails, it reveals instructions and selects the text in a read-only field. |

```mermaid
flowchart LR
    Viewer["User"]
    subgraph Browser["Browser loads index.html"]
        Markup["HTML · profile and controls"]
        Styles["CSS · responsive layout and theme colors"]
        Theme["JavaScript · theme toggle"]
        Copy["JavaScript · copy profile"]
    end
    Preferences["Browser storage and system theme preference"]
    Clipboard["Browser clipboard"]
    Viewer --> Markup
    Styles -->|styles| Markup
    Markup -->|theme button click| Theme
    Theme -->|root class and button state| Markup
    Theme <-->|reads preference and saves selection| Preferences
    Markup -->|copy click and displayed profile fields| Copy
    Copy -->|writes profile text| Clipboard
    Copy -->|shows feedback or fallback| Markup
```

### Theme selection and persistence

```mermaid
flowchart TD
    Load["Open the page"] --> Saved{"Saved theme available?"}
    Saved -->|Yes| UseSaved["Use saved theme"]
    Saved -->|No| System["Read system color preference"]
    UseSaved --> Apply["Apply theme and update toggle state"]
    System --> Apply
    Apply --> Wait["Wait for the next toggle"]
    Wait -->|User activates theme button| Flip["Switch theme and update toggle state"]
    Flip --> Store["Try to save selection in local storage"]
    Store --> Wait
```

If storage is blocked, the system preference provides the initial theme and the toggle still works for the current page.

### Copy profile and manual fallback

```mermaid
flowchart TD
    Click["Select Copy profile"] --> Read["Read the name, role, and skills from the card"]
    Read --> Format["Format the profile as three lines"]
    Format --> Write["Try to write text to the clipboard"]
    Write -->|Success| Confirm["Show Profile copied!"]
    Write -->|Unavailable or rejected| Reveal["Show manual copy instructions and the read-only text field"]
    Reveal --> Select["Focus the field and select the profile text"]
    Select --> Manual["User copies the selection"]
```

## Verification

- Headless Chrome showed no horizontal overflow at 320 x 568, 390 x 844, 844 x 390, and 1440 x 900. The copy button was visible without scrolling at 320 x 568. The short landscape viewport required a small vertical scroll.
- Verified the initial system theme, keyboard activation with Tab and Space, switching in both directions, and persistence after reloading the local file.
- Read the copied profile back from Chrome's clipboard and verified the success message. Forced a clipboard rejection and verified the visible instructions, keyboard focus, and selection of the full profile text.

The viewport checks used Chrome emulation. Physical phones and Safari were outside this test run.
