
Graphical User Interface


	* Menus

		* File - Options to save and load configuration
		* Configurations - View and edit configurations

			* Show Configuration - Opens pop-up window with current configurations.
			* Edit Primary Server - Edit primary server host and port. 'Set' button will set it in config module to allow you to save it to file. 'Set and Load' will set it in config and also change the Earthworm client connection in current execution to new server/port.
			* Edit Secondary Server - Edit secondary server host and port. 
		* Options - Enable outputs useful for debugging

			* Print Stream - Print stream object to STDOUT
			* Print Data - Print calculated RSAM and/or SSAM to STDOUT
			* Print Debug - Print additional output to STDOUT that may be useful for debugging (but really isn't at the moment).
		* Help - Help menu

			* About - Date of last build and e-mail of author.
	* Table

		* Rows - Contain stations available in Wave Server; based on inventory_filter in config.
		* Columns

			* Station - Station:Channel:Network:Location
			* Start - Start time of available data in Wave Server for station
			* End - End time of available data in Wave Server for station
			* RSAM 1 Min - Nothing if it is not being calculated. Checkmark if it is configured to be calculated but have not calculated the first one yet. Otherwise the calculated 1 min RSAM value.
			* RSAM 10 Min - Nothing if it is not being calculated. Checkmark if it is configured to be calculated but have not calculated the first one yet. Otherwise the calculated 10 min RSAM value.
			* SSAM 1 Min - Nothing if it is not being calculated. Checkmark if it is configured to be calculated.
		* Clicking on the RSAM 1 Min, RSAM 10 Min, SSAM 1 Min columns will toggle the calculations on or off for the station in selected row.
		* Right clicking on a row will provide following options:

			* Calculate RSAM and/or SSAM for custom time range.
			* Plot 1 minute waveform
			* Plot 1 minute spectogram.
	* Logging

		* Basic output is made to standard output.  This is the console window that opens when running from Window, or in the terminal for Linux.
		* Some logging is also done to log file specified in the configuration file.
	* Right click menu

		* Query Custom Time Range - Opens the custom query dialog window for the channel the mouse is over when right-clicking.



		* Select options, time range, and output directory.
		* Recommend keeping time range short as possible.  Calculations for long time ranges will take a while.
	* Plot Waveform - Plot one minute wave form of the channel mouse is hovered over.  Requires that one minute data (for RSAM or SSAM) be selected for it to work.
	* Plot Spectrogram - Plot one minute spectrogram of the channel mouse is hovered over.  Requires that one minute data (for RSAM or SSAM) be selected for it to work.
