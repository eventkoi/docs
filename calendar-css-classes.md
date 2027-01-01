# EventKoi: Style the Calendar with CSS

Every part of the EventKoi calendar has its own `eventkoi-` class, so you can restyle it without editing the plugin. This page lists those classes for the month, week and list views, checked against EventKoi Lite and Pro 1.5.7.3.

To add your own content to events in the grid, such as an image or a custom field, see [Calendar Grid Content](./calendar-grid-content.md).

---

# Check your editor's style settings first

You may not need CSS. This is what you can style without it:

| How you add the calendar | Calendar style settings |
| --- | --- |
| Block editor (EK Events Calendar block) | Accent colour |
| Elementor (EventKoi Calendar widget) | The most options: colours, day names, toolbar buttons, search box, view switcher and list view text. Filter buttons and event count in Pro |
| Bricks (EventKoi Calendar element, Pro) | Day names only: typography, colour, background and hover colours |
| Beaver Builder (EventKoi Calendar module) | Day names only: typography, colour, background and hover colours |
| Divi 4 and Divi 5 (EventKoi Calendar module) | No calendar-specific style settings |
| Shortcode | None of its own |

Every method also follows the calendar's own colour, set under **Events > Calendars**.

For anything else, use the classes below. They work however you add the calendar.

---

# Before you start

- **Add `!important`.** EventKoi marks many of its own styles `!important`, so a plain rule often has no effect.
- **Start your selector with `.eventkoi-front`.** This makes your rule more specific than EventKoi's defaults.
- **Use the `eventkoi-` classes.** Avoid the `fc-` and utility classes (such as `text-sm`) in the markup. They come from the libraries EventKoi is built with and may change.

Add your CSS under **Appearance > Customize > Additional CSS**, in the Site Editor's **Additional CSS** panel, or in your child theme.

---

# Examples

Restyle event titles in the grid:

```css
.eventkoi-front .eventkoi-calendar-grid .eventkoi-calendar-event-title {
	font-weight: 700 !important;
}
```

Change the circle around today's date:

```css
.eventkoi-front .eventkoi-calendar-grid .eventkoi-calendar-day-today .eventkoi-calendar-day-number {
	background: #c2410c !important;
	color: #fff !important;
}
```

Hide the Subscribe button:

```css
.eventkoi-front .eventkoi-calendar-subscribe {
	display: none !important;
}
```

To style one calendar only, place it inside a Group block with its own class, such as `workshops`, and start your selector with `.workshops`.

---

# Toolbar

| Class | What it targets |
| --- | --- |
| `.eventkoi-calendar-toolbar-wrap` | The area around the toolbar |
| `.eventkoi-calendar-toolbar` | The toolbar |
| `.eventkoi-calendar-period` | The month or week heading that opens the date picker |
| `.eventkoi-week-picker` | The week picker |
| `.eventkoi-calendar-nav` | The previous and next buttons together |
| `.eventkoi-calendar-nav-button` | Both previous and next buttons |
| `.eventkoi-calendar-nav-prev` | The previous button |
| `.eventkoi-calendar-nav-next` | The next button |
| `.eventkoi-calendar-today` | The Today button |
| `.eventkoi-calendar-views` | The view switcher |
| `.eventkoi-calendar-view` | Each view button |
| `.eventkoi-calendar-view-month` | The month view button |
| `.eventkoi-calendar-view-week` | The week view button |
| `.eventkoi-calendar-view-list` | The list view button |
| `.eventkoi-calendar-search` | The search box |
| `.eventkoi-calendar-search-input` | The search field |
| `.eventkoi-calendar-subscribe` | The Subscribe button |
| `.eventkoi-calendar-meta` | The row that holds the timezone label |
| `.eventkoi-calendar-timezone` | The timezone label |
| `.eventkoi-calendar-timezone-icon` | The timezone icon |

## Filters (Pro)

| Class | What it targets |
| --- | --- |
| `.eventkoi-calendar-subbar` | The bar under the toolbar |
| `.eventkoi-calendar-filters` | The group of filters |
| `.eventkoi-calendar-filter` | Each filter button |
| `.eventkoi-calendar-filter-icon` | The filter icon |

---

# Month and week views

| Class | What it targets |
| --- | --- |
| `.eventkoi-calendar-grid` | The whole grid |
| `.eventkoi-calendar-day-header` | The day names above the grid |
| `.eventkoi-calendar-day` | Each day |
| `.eventkoi-calendar-day-today` | Today |
| `.eventkoi-calendar-day-other` | Days from the previous or next month |
| `.eventkoi-calendar-day-number` | The date number (month view) |
| `.eventkoi-calendar-slot-label` | The time labels (week view) |
| `.eventkoi-calendar-event` | Each event |
| `.eventkoi-calendar-event-dot` | The coloured dot (month view) |
| `.eventkoi-calendar-event-time` | The event time |
| `.eventkoi-calendar-event-title` | The event title |
| `.eventkoi-calendar-more` | The "+2 more" link |
| `.eventkoi-calendar-more-long` | The link text on wider screens |
| `.eventkoi-calendar-more-short` | The shorter link text on narrow screens |
| `.eventkoi-event-popover-title` | The title in the pop-up shown when you click an event |

The `.eventkoi-grid-event` classes appear only when you add your own content with the [grid content filter](./calendar-grid-content.md).

---

# List view

| Class | What it targets |
| --- | --- |
| `.eventkoi-calendar-list-items` | The list of events |
| `.eventkoi-calendar-list-item` | Each event |
| `.eventkoi-calendar-list-image` | The event image |
| `.eventkoi-calendar-list-content` | Everything beside the image |
| `.eventkoi-calendar-list-date` | The date and time |
| `.eventkoi-calendar-list-calendar` | The calendar name |
| `.eventkoi-calendar-list-title` | The event title |
| `.eventkoi-calendar-list-summary` | The description text |
| `.eventkoi-calendar-list-location` | The location |
| `.eventkoi-no-events` | The message shown when there are no events |

## Differences between Pro and Lite

| Class | Tier | What it targets |
| --- | --- | --- |
| `.eventkoi-calendar-list` | Pro | The whole list view |
| `.eventkoi-calendar-list-items--columns` | Pro | The list when shown in columns |
| `.eventkoi-calendar-count` | Pro | The event count |
| `.eventkoi-pagination` | Pro | The page numbers |
| `.eventkoi-calendar-list-meta` | Lite | The row that holds the timezone label in list view |
