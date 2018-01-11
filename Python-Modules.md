RsamSsam is written in Python and contains the following modules:


	* RsamSsam- This is the point of entry.  Execute this code to start RsamSsam.
	* config - Stores software execution configuration. By default it reads a JSON formatted configuration file called 'default-config.json'. Other JSON formatted configurations files can be loaded or created from within the application.  Below is an example of default-config.json:

{
    "stations": {
        "FMW:EHZ:UW:": [1,1,1],
        "LO2:EHZ:UW:": [1,0,0],
        "OBSR:BHZ:CC:": [1,1,1],
        "STAR:EHZ:UW:": [1,1,1]
    },
    "rsam_directory": "E:\\Data\\RSAM2017",
    "ssam_directory": "E:\\Data\\SSAM2017",
    "inventory_filter": {},
    "primary_port": 16030,
    "primary_server": "127.0.0.1",
    "secondary_port": 16022,
    "secondary_server": "pubavo1.wr.usgs.gov"
}

	* "stations" - Dictionary of station:channel:network to list of which calculations are enabled, i.e. [ 1 minute RSAM, 10 minute RSAM, 1 minute SSAM ].  
	* "rsam_directory" - Where on file system to output RSAM files.
	* "ssam_directory" - Where on file system to output SSAM files.
	* "inventory_filter" - Dictionary of what to filter inventory list on. If empty defaults to:

    inventory_filter={
                    'network':'*',
                    'station':'*',
                    'channel':'*Z',
                    'location':'*'
                }


		* "log_file" - Log file output.
		* "primary_port" - Wave Server port to connect to.
		* "primary_server" - Wave Server host to connect to.
		* "secondary_port" - Secondary Wave Server port to connect to if primary server is unavailable.
		* "secondary_server" - Secondary Wave Server host to connect to if primary server is unavailable.
	* ui - This module contains all of the GUI generation and functions.
	* controller - This module does bulk of the processing and also stores relevant data not found in config.  It uses ObsPy library to simplify data access to Earthworm.
	* rsam - Calculates RSAM and writes to file. DC offset calculated and removed from the RSAM values.

		* Read 60 (or 600) seconds worth of data into stream for a given station.
		* Remove masked (invalid) data from all traces.
		* Calculate DC offset (or bias) as sum of trace data values divided by number of valid sample points.
		* Max is the largest value in the stream. Min is the lowest value in stream. DC offset is not accounted for.
		* RSAM is calculated as the sum of the rectified values divided by number of valid samples, minus DC offset
	* ssam - Calculates SSAM and writes to file.

		* Read 60 seconds worth of data into stream for a given station.
		* Remove NaN values from all trace data
		* Use modified form of obspy spectrogram function that uses matplotlib.specgram function.

			* Input

				* Sample rate
				* Percentage of overlap of sliding window = 0.9
				* NFFT=1024
				* Mode=PSD
				* Scale by Frequency=False
			* Output

				* 1D Frequency
				* 1D Time
				* 2D spectral data [len freq]x[len time]
		* Take the average of all of the spectral values associated with frequencies in a given band.  That is the SSAM value.


The code can be compiled into an executable (.exe) file using PyInstaller. The default-config.json file should reside in the same level as the executable.  The obspy package may also need to be made available separately as PyInstaller did not package it up for some reason.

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


File Outputs

	* RSAM output filename in RSAM_<yyyymmdd>_<station>_<channel>_<network>_<location>_<duration in seconds>.csv

		* Column 1 is date/time of RSAM calculation. It indicates the end of the period (1 min or 10 min) for which data was calculated.
		* Column 2 is the RSAM value with DC offset accounted for (i.e. removed)
		* Column 3 is the max amplitude value for duration
		* Column 4 is the min amplitude value for duration
		* Column 5 is the number of sample points used.  When the trend changes here it may indicate missing data.
		* Column 6 is the estimated DC offset.  
		* Example:

15-Feb-2017 00:31:00, 6, 59, -4, 6001, 29

	* SSAM output file name is SSAM_<yyyymmdd>_<station>_<channel>_<network>_<location>_<duration in seconds>.dat

		* Data is space delimited
		* First value is the date/time of SSAM calculation. It indicates the end of the period (1 min) for which data was calculated.
		* The following values correspond to the SSAM values for each frequency band.  Currently the bands used are 
[0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5, 5.5, 6, 8, 10, 15, 20 ]
		* Upper threshold of band is not included.  For example, in the 1 to 1.5 band the 1.5 is not included.
		* In example below, 00099 is the SSAM value for the frequency band 0 to 0.5.  00109 is the SSAM value for frequency band 0.5 to 1. And so forth.

16-Feb-2017 00:13 00099 00109 00115 00113 00105 00091 00074 00060 00049 00045 00043 00042 00056 00069 00073 00088 0033

