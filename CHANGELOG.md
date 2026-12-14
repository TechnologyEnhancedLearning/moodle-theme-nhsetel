# Changelog

## [v1.1.0] - 2026-12-14

- Added an internal scrollbar on the left-hand drawer menu to improve user experience when courses contain a large number of sections
- Fixed left-hand drawer state persistence so its open/closed state is remembered when navigating between pages.
- Fixed visibility issue of notification controls toggles
- Fixed course banner title alignment issue
- Fixed tiles course format issue with overlay overlapping footer
- Fixed issue with inconsistent alignment of ordered and unordered lists 
- Fixed issue with RHS drawer gap at top when page scrolls and header moves upwards
- Fixed issue with large and inconsistent gaps between LHS drawer and page content
- Fixed issue with enlarged checkbox alignment and display
- Fixed issue with inline SCORM content displaying with a very short height
- Added bottom margin to page content headings and paragraphs


## [v1.0.1] - 2026-10-05

- Fixed shared template logic to resolve UI rendering issues preventing the CK Editor and resource search components from displaying correctly.

## [v1.0.0] - 2026-09-30

- Initial public release of the NHS England TEL Moodle theme
- Established new baseline from NHS Leadership Academy fork (13 Jan 2025)
- Upgraded to NHSUK Frontend v10.x
- Added API-driven dynamic navigation links and search autosuggestions (API base URL configurable in theme settings)
- Added full-screen toggle buttons for SCORM content
- Added theme settings to toggle visibility of 'My courses' and 'Calendar' links (hidden by default)
- Disabled sticky header to allow viewing autosuggestions on small screens

---

## Legacy Leadership Academy History

**2024-12-02.01**
- Footer debug tweaks

**2024-10-08.01**
- Integrated NHSUK Frontend Framework 9.x (BOOST child theme)
- Moodle Boost and Bootstrap SaSS overload added (fonts and base styles)
- NPM scripts added for building minified CSS and changes watch (NHSUK is no longer compatible with Moodle SASS scripts)
- Implemented header and footer changes
- Fixed notifications text styling
- Thumbnail and favicon updates
- Breadcrumb tweaks
- Header search tweaks

**2022-03-08.01**
- Integrated NHSUK Frontend Framework 6.x (BOOST child theme)
- CSS Extended NPM scripts
- Integration of NHSUK Frontend and NHSE SaSS with Moodle Boost and Bootstrap (Compiled by Moodle on the fly)