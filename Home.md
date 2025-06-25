# Fields

Instructions on how to configure the automation settings and input enrollment details.

### Login Email
* Your university email address.

### Login Password
* Your password used for the account with the above email address.

### Browser Choice
* Select which browser engine to use for automation.
* Chrome is recommended for better compatibility and performance.
* You must **have the selected browser installed** on your system, it is not automatically installed.

### Headless Mode
* When enabled, a minimal browser instance will run in a background process without opening a window.
* It is _recommended_ to **keep this option disabled** as it sometimes causes issues with the navigation and CSS selectors.
* Headless mode is technically faster, mainly for startup, but you lose the ability to take over control of the browser if something breaks halfway.

### Dry Run Mode
* When enabled, the program simulates the enrollment process without actually enrolling.
* Use this to test your configuration and see what would happen without making changes.
* You can use this option while enrollments are still closed. It works by using the visibility checkbox (which shows/hides time slots in the schedule) to simulate selecting a slot, instead of using the actual enrollment checkbox that only appears when enrollment opens.

### Enrollment Index
* The position number of the enrollment period you want to use from the available list.
* This corresponds to the row number in the enrollment table (starting from 1).
* Check the InfoRestudante portal to see which enrollment periods are available.

### Schedule Table
* Pick a table file containing your class preferences, both CSV and modern spreadsheet files are accepted.
* The table must have exactly 4 columns with the following structure:
  * **Column 1**: Class ID (e.g., `1001031`, `2045421`) - the unique identifier for each course, which you can get from the enrollment page.
  * **Column 2**: PL (Practical Lab) preferences - class numbers separated by `#` (e.g., `1#2#3`).
  * **Column 3**: TP (Theoretical-Practical) preferences - class numbers separated by `#` (e.g., `1#2`).
  * **Column 4**: T (Theoretical) preferences - class numbers separated by `#` (e.g., `1`).
* The **first row** is used for column headers and is **skipped/reserved**.
* You can leave any of the last 3 columns empty if you don't have preferences for that class type or if the course does not have those classes.
* The program will try to enroll in your preferences in the number order specified in cell, from left to right.

# Tips

Recommendations before running the automation:

* Test with Dry Run mode enabled first to verify your configuration.
* Double-check your login credentials before running.
* Ensure your schedule table follows the exact 4-column format.
* Verify all class IDs in your table match those shown in InfoRestudante.
* Check that the enrollment period you selected is still open.
* Have your browser (Chrome or Firefox) installed and updated.
* Monitor the log output for status messages and error information.
* Remember that the first row of your schedule table is considered headers and will be skipped.
* Use the enrollment index carefully - double-check which enrollment period you're targeting.

# Troubleshooting

Common issues and solutions.

#### Login failed
* Verify your email and password are correct.
* Check if your account is locked or requires additional authentication.
* Ensure you're using your university credentials, not personal email credentials.

#### Browser initialization failed
* Make sure you have Chrome or Firefox installed on your system.
* Try switching to a different browser option.
* Update your browser to the latest version.
* Check if your antivirus software is blocking the browser automation.

#### No supported browser found
* Install either Google Chrome or Mozilla Firefox on your system.
* Ensure the browser executable is in your system's PATH.
* Try running the program as administrator if on Windows.

#### Failed to find enrollment with index
* Check the enrollment index number you specified.
* Log into InfoRestudante manually to see how many enrollment periods are available.
* Remember that indexing starts from 1, not 0.

#### Table loading failed
* Verify your CSV or Excel file is properly formatted.
* Ensure the file has exactly 4 columns.
* Check that the file is not corrupted and can be opened in Excel or a text editor.
* Make sure the file path is correct and accessible.

#### Class not found
* Verify the class IDs in your schedule table match exactly with those in InfoRestudante.
* Check for typos or extra spaces in class IDs.
* Some classes might not be available for the selected enrollment period.

#### Schedule choice not available yet
* The enrollment period for that specific class might not be open yet.
* Check the enrollment calendar for when each class opens for registration.
* The program will skip classes that aren't available and continue with others.

#### Class is full or mandatory
* The program will automatically skip full classes and continue with your next preference.
* Mandatory classes are automatically enrolled and don't require manual selection.
* Check if you have alternative preferences for full classes.