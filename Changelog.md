# ChangeWindows 4.10.6
This update is mainly to support ChangeWindows 3.x-URLs.

## And further
- Restore support for changewindows.org/platform/{platform} urls

# ChangeWindows 4.10.5
ChangeWindows 4.10.5 is a hot fix release to restore Team in the timeline.

## And further
- The ellipses menu has been reorganized and updated to include a link to ChangeWindows Preview

## Fixed issues
- Fixes an issue that caused Team to be filtered from the timeline

# ChangeWindows 4.10.4
ChangeWindows 4.10.4 is designed to make ChangeWindows 4.10 compatible with the ChangeWindows 4.11 database and data. Or in other words, ignore any platform that has an ID above 6.

## Data
- Support the ChangeWindows 4.11 database on version 4.10

# ChangeWindows 4.10.3
ChangeWindows 4.10.3 is a minor update which fixes 2 bugs.

## Fixed issues
- Fixes an issue where some rings could not be promoted correctly in the Backstage.
- Fixes an issue where Holographic would not show Fast Ring dates in the release overview for milestones.

# ChangeWindows 4.10.2
ChangeWindows 4.10.2 is a hotfix release to fix an issue with the Customize settings in version 4.10.1 among other minor changes.

## And further
- Alters the Settings link to reflect changes made in 4.10.0 in the Backstage to Customize

## Fixed issues
- Fixes incorrect focus and hover style in the ellipses menu
- Fixes an issue resulting in Customize no longer being able to save settings
- Fixes an issue that resulted in unreadable text in the footer in dark mode

# ChangeWindows 4.10.1
ChangeWindows 4.10.1 is a minor maintenance update mostly to introduces a Fast and Slow Ring for Holographic.

## Content
- Splits up the Preview Ring into the Fast and Slow Ring for Holographic
- As per policy, the platform order has been altered to put Holographic and Team before Mobile
- The deprecated Rings page has been updated to show the new Holographic rings

## And further
- Changes the way ChangeWindows stores  @cookies

## Fixed issues
- Fixes an issue where some Windows Phone builds would be assigned to the incorrect milestone

# ChangeWindows 4.10
Welcome to ChangeWindows 4.10. Today's update is introducing a brand new timeline and a bunch of other changes.

## Update notices
### User settings
Due to major changes to the available settings, your personal settings won't be remembered between ChangeWindows 4.9.2 and 4.10.0. If you like using the dark UI and/or your own accent, you'll have to set it up again.

### ChangeWindows Apps
In ChangeWindows 4.10, we are deprecating the HWA integration for our apps. This means that while the apps will continue to work as they have in the past for now, a future version of ChangeWindows will remove app integration (like Cortana, custom titlebars, etc.). This might already happen with ChangeWindows 4.11.

## Features
- Timeline will now show the rings on top of the page when selecting a specific platform.
- Rings on the Timeline can now be expanded into all Rings per milestone.
- Rings has been removed in favor of Timeline.
- My Windows will now be platform-specific for IoT, starting with Windows 10 IoT version 1803.

## Content
- The build info heading now shows the version in the title and name as subtitle instead of the other way around.

## Filters and settings
- Combine can no longer be disabled.
- Platforms can no longer be hidden in their entirety from ChangeWindows.
- Accents can no longer be forced on the Milestone and Build pages.
- Updates descriptions on settings to reflect new changes, improved responsive design.
- ee0b246 Introduce a new set of accent colors.
- Drop the light and dark theme and rename light colorful and dark colorful.
- Drop support for seasonal themes completely.

## User Interface
- Timeline will now show a tab interface to select a platform instead of a dropdown.
- The main Timeline and platform-specific Timelines no longer share a page.
- Removes My Windows from the main Timeline UI.
- The partial Rings overview is no longer displayed on Timeline when expanding to the full overview.
- Introduces updated design for cards, lists and navs with more Fluent Design elements (like noise).
- Revamps the footer to include more navigational items.
- Design cleanup for Milestone blocks to be more in line with the ChangeWindows UI.
- Introduce new brand color for ChangeWindows.
- Update wordmark design to reflect new logo.
- Updated favicon to reflect new logo.
- Updates platform icons for a more streamlined look.

## SCSS
- Cards are no longer colored white by default and other minor enhancements to cards.
- Removes old CSS for transforms.
- Make accent color selection larger on the settings page.
- Rewrite the accent system, results in a 13% smaller CSS file.

## Management
- Update login to reflect new logo.

## And further
- Filter arguments now are set with parameters in the url instead of a cleaned-up format.
- The main Timeline sidebar no longer links to the Rings page when clicking on headers, but instead to the platform-specific Timeline.
- Milestone titles in the Rings overview on Timeline are now clickable, cleans up old Milestone CSS.
- Removes a number of old legacy checks specifically for Windows 10 Mobile.
- Updates "No builds found" errors to reflect new changes to Settings.
- Update the GitHub Readme.md file to reflect new branding.

### Frameworks and 3rd parties
- Updates Font Awesome from version 5.0.4 to 5.0.6.

## Fixed issues
- Fixes an issue where the platform could get set to an empty string on the Timeline.
- Fixes an issue where a requested for the Broad ring for the Team platform would be send twice.
- Fixes an issue where the ```$rings```-variable would be assigned twice on the same page for 2 different purposes.
- Fixes an issue where buttons with the ```btn-primary```-class would be displayed with black text instead of white.
- Fixes an issue where the accent would not be properly applied to a ```card-tile``` that was set to the color ```primary```.
- Fixes an issue where the navbar could get behind other elements.
- Fixes previous removal of milestone styling code.

# ChangeWindows 4.9.2
ChangeWindows 4.9.2 is a minor update to include support for Microsoft's updated Windows 10 support policy and fixing some small bugs.

## Content
- Adds support for Main Extended support to milestones.

## Fixed issues
- Fixes an issue where vNext changelogs would search for ```99999.md``` instead of ```99999.99999.md```, as the new convention since 4.9.1 describes.

# ChangeWindows 4.9.1
ChangeWindows 4.9.1 is a minor maintenance update, mostly consisting out of code clean-ups, framework updates and improvements. 4.9.1 is the first time we've done a real point-release since ChangeWindows 2.

With 4.9.1, we also depart from our monthly update cycle and will update the website when we feel like we've got something nice to share. This should provide us with more resources to spend on building ChangeWindows 5. But of course, we also have plenty more coming to ChangeWindows 4 (like a redesigned home, progessive web app support, and more).

## Content
- Changelogs from ChangeWindows\Content are now required to include a delta in their filename to appear. Delta updates upon builds with a changelog will no longer repeat the full changelog of that build.
- On the "Rings" page, headings like milestone names and platforms are now clickable and will redirect to their respective pages.
- Code for Mobile's Insider Preview rings has been removed from both index and Rings.

## Filters and settings
- The snow theme is no longer available as an option.
- 2018 has been added as a new time filter where it was previously missing from the list of years.

## User Interface
- Timeline headings are now have a ```font-weight``` of ```700``` instead of ```500```. The footer now uses a ```font-weight``` of ```16px``` instead of ```14px```. Clean up LESS comments.
- Whenever a tabbed UI is used, instead of reflowing for a small screen, it will now stay on one line and become scrollable instead.
- Tabbed UIs will no longer show "Holographic" as "Holo" on small screen, instead, "Holographic" will be shown.
- "Release Preview" will now be shortened to "Preview" instead of "Release".
- All tiles now use the short date notation, ring tiles will now show thedate in a bold font.

## Management
- Revamped Backstage login using new Bootstrap 4 features.

## And further
- The ChangeWindows version is now noted as X.Y.Z instead of X.Y.YYMM.Z, eg. 4.9.1 instead of 4.9.1802.1.
- Improved coding conventions.
- URLs using the ChangeWindows 3.2-era ```/desktop``` parameter will no longer work.
- Old ```/platform```-urls are no longer supported, the ```/filter```-urls are now deprecated and will be removed in a future version.
- Drops code that was originally designed to check for Windows 10 Mobile's Redstone 3 builds (which never came).

### Frameworks and 3rd parties
- Updates Bootstrap from version 4.0.0 beta 3 to 4.0.0.
- Updates Font Awesome from version 5.0.2 to 5.0.4.
- Updates Matomo tracking code in the footer.
- The CSS for ChangeWindows is now generated from SCSS files instead of LESS.

## Fixed issues
- Fixes an issue in Backstage where a milestone id of a milestone would be compared to milestone object of a release instead of a milestone id resulting in the Milestone-dropdown always selecting the latest milestone rather than that release's milestone.
- Fixes an issue where editing a Patron would result in a duplication of that Patron with the new info instead of updating the existing Patron. Also fixes a missing ```id```-field for the Edit Patron page.
- Fixes the incorrect width for Server LTSC on the Rings-page where for ```xs```-sized screens.
- Fixes an issue where the Rings page would request the Semi-Annual Channel (Broad) for Team twice.
- Fixes Parsedown being loaded for the index timeline where it isn't being used. This was left over code from ChangeWindows 3 when we still showed release notes on the main page.