# EventKoi: Customize What Events Show in the Calendar Grid

Each event in the calendar grid shows a colored dot, the time and the title. The `eventkoi_calendar_grid_event_content` filter lets you add your own content to an event, such as an image or a custom field, or remove any of those parts.

It applies to the month and week views of the calendar, in EventKoi Pro and EventKoi Lite. It is available from EventKoi 1.5.0.0.

---

# What you can change

The filter receives an array with one entry per part of the event:

| Key | Type | What it does |
| --- | --- | --- |
| `before` | string | HTML shown above the time and title. Empty by default. |
| `show_dot` | bool | Show the colored dot in month view. On by default. |
| `show_time` | bool | Show the time. On by default. |
| `show_title` | bool | Show the title. On by default. |
| `after` | string | HTML shown below the time and title. Empty by default. |

It also receives two more arguments:

- `$event`: the calendar row for this event, including `title`, `start`, `end`, `url`, `thumbnail` and `location_line`.
- `$event_id`: the event's post ID, for reading custom fields.

Add the snippets below to a small custom plugin, an MU plugin, or a trusted code snippets plugin.

---

# Show the event image and a custom field

```php
add_filter(
	'eventkoi_calendar_grid_event_content',
	function ( $content, $event, $event_id ) {
		if ( ! empty( $event['thumbnail'] ) ) {
			$content['before'] = sprintf( '<img src="%s" alt="" />', esc_url( $event['thumbnail'] ) );
		}

		$room = get_post_meta( $event_id, 'room', true );
		if ( $room ) {
			$content['after'] = '<small>' . esc_html( $room ) . '</small>';
		}

		return $content;
	},
	10,
	3
);
```

Images are limited to the width of the event, so they stay inside the calendar cell.

---

# Remove the time

```php
add_filter(
	'eventkoi_calendar_grid_event_content',
	function ( $content ) {
		$content['show_time'] = false;

		return $content;
	}
);
```

---

# Replace the title with your own content

```php
add_filter(
	'eventkoi_calendar_grid_event_content',
	function ( $content, $event ) {
		$content['show_title'] = false;
		$content['show_dot']   = false;
		$content['before']     = '<strong>' . esc_html( $event['title'] ) . '</strong>';

		return $content;
	},
	10,
	2
);
```

---

# Styling

When an event has `before` or `after` content, it is wrapped in these classes:

- `.eventkoi-grid-event`: the whole event.
- `.eventkoi-grid-event__before`: your `before` content.
- `.eventkoi-grid-event__main`: the dot, time and title.
- `.eventkoi-grid-event__after`: your `after` content.

---

# Good to know

- `before` and `after` go through `wp_kses_post`, so scripts are removed.
- Taller events take more room, so month view may move more events into its "+ more" link.
- The list view, the event popover and the calendar preview in the block editor are not affected.
