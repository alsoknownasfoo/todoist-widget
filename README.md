# Todoist Custom Widget for Glance

This repository contains a custom Todoist widget for Glance, following the conventions of the [glanceapp/community-widgets](https://github.com/glanceapp/community-widgets) repository.

## Installation

Copy the entire `todoist-widget` directory into your Glance widgets directory.


## Usage

1. Copy the `todoist-widget` directory into your Glance widgets directory.
2. Include the widget in your `glance.yml` as shown below:

	 ```yaml
	 document:
		 head: |
			 $include: todoist-widget/todoist-widget-js.html
	 pages:
		 - name: home
			 columns:
				 - size: full
					 widgets:
						 - $include: todoist-widget/todoist-widget.yml
	 ```

3. Configure your Todoist API token in the widget settings panel after adding the widget to your dashboard.
4. The widget will display your Todoist tasks and allow you to add, edit, complete, and delete tasks directly from Glance.

## Contributing

Contributions are welcome! Please open issues or pull requests for improvements or bug fixes.

## License

GPL-3.0-or-later