# ArchivesSpace Alerts

Provides an alert banner and static page for communicating service and system alerts to patrons and archivists via the ArchivesSpace public and staff user interfaces. This allows us to control the alert and page text for our service alerts separately from the rest of our PUI customizations, and positions the plugin to potentially be contributed as core code to the ArchivesSpace application one day.

## How it works (PUI)

The plugin makes use of the existing support for `views/body_top.html.erb` to display an announcement alert above the main content of the PUI, if the `display_announcement` setting is turned on in the provided `plugin_init.rb` file. There is also a controller/view set up for `alerts` to display a separate Service Alerts page. The content of the alert and the page text is driven by the `locales/en.yml` file.

## How it works (staff interface)

Because the frontend has no equivalent `views/body_top.html.erb` file, the frontend announcement contains an override to the `shared/header_global` partial which appends the announcement banner code to it (displayed conditionally on whether the `display_frontend_announcement` config flag is set to `true`). Like the PUI announcement, alert text is controlled via a locale. The frontend code also contains CSS for controlling font, background color, etc. because for Penn State those things differ from both the ArchivesSpace code and Penn State's brand book.

## Still to be done

* support for service alerts for other (non-UP) repositories