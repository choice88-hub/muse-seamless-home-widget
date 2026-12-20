# Seamless Home Widget

## Goal

- Build a home screen where the wallpaper and a large space widget look like one continuous picture, so the home screen itself feels like a social-game home screen without opening the space.

- Keep the layout fixed. The large widget occupies the upper area of the home screen, and two rows below it stay free for the user's app icons and dock.

- Treat the widget content and the space interior as toppings chosen after the seamless base works. Do not block the base build on content decisions.

## Prepare the wallpaper

- Ask the user for one wallpaper image. A vertical image with a clear subject in the upper half and a calmer surface in the lower half works best, because the lower rows hold app icons.

- Check where the subject sits. Faces and important details should fall inside the widget area, not across the boundary between the widget and the app rows.

- Prepare a matching lock-screen variant when the user wants one, such as the same scene without the character, so unlocking feels like the character appears.

- Warn the user that screenshots for sharing may show the carrier name, notifications, or schedule details, and crop or retake before publishing.

## Build the seamless widget

- Create a space whose widget view shows the exact crop of the wallpaper that sits behind the widget position, at the same scale and offset as the wallpaper itself.

- Overlay only changing information on top of that crop, such as weather, schedule, or a speech bubble. Keep overlays small and placed on calm areas of the picture.

- Keep the picture still. Do not move or stretch the character or background, because vertical motion breaks the illusion that the widget is part of the wallpaper.

- Ask the user to place the widget on the home screen over the same wallpaper and send a real-device screenshot.

- Compare the screenshot against the wallpaper and fix pixel-level misalignment in position and scale. Lines crossing the widget edge, such as shelves or furniture, reveal even a few pixels of offset.

- Repeat the screenshot and adjustment loop until the user confirms the seam is invisible. Claim only what the screenshot confirms, and name what still needs a device check.

## Choose the widget content

- After the base blends in, ask what the user wants to see without opening the space. Weather and today's schedule are good defaults.

- Keep widget information readable at a glance. One or two items beat a dense dashboard, because the picture is the point.

- Use connected data only when the user has connected it, such as a calendar. Say plainly when a data source is not connected yet.

## Customize the space interior

- Build the opened space on the same picture, fixed in place, and let information panels slide or appear over it. The room or scene must not jump when the space opens.

- Offer toppings the user can add or swap later, such as a menu of links, expression changes by time of day, tap reactions, notes, or sale and video information.

- Add toppings one at a time and confirm each on the device. A topping that moves the background or the character vertically usually feels wrong and should be redesigned.

- Keep heavy video loops out of the widget. Short, light motion or still images with small sway and blink stay smooth on the phone.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
