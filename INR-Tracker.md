<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/main.JPG">

<h2>Introduction</h2>
INR Tracker is a comprehensive desktop application intended to assist with the management of anticoagulation clinics. Specifically, for patients on warfarin. Overall, this application can create patient profiles, tracking of INR results, record clinically significant events, and to derive metrics from data.

All information is stored locally in a relational database called <b>inr_tracker.db</b>. <i>Deleting or moving this file will erase all records.</i>

Each patient has an <b>identifier</b>, which will be referred to as a medical record number (MRN). The MRN is added upon creation of a new patient profile. The MRN cannot be changed later. If an MRN is on record, the patient profile will be displayed.

<h2>Creating a New Patient Profile</h2>

<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/new%20patient.JPG">
<ul>
    <li>From the main window, click on the "New Patient" button. A New Patient dialog will appear.</li>
    <li>Enter the requested information: medical record number, first name, last name, date of birth (YYYY-MM-DD),
        indications and INR goal. Note that the anticoagulation status can only be Active for new patients.</li>
    <li>New indications can be entered where prompted, or from the main menu.</li>
    <li>Invalid entries in any of the text boxes, or failure to enter at least one indication, will cause an error
        message to appear.</li>
</ul>

<h2>Patient Profile - Summary Tab</h2>
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/patient%20profile.JPG">

<ul>
    <li>From the main window, a medical record number can be entered and searched for. If a matching record is found, the patient profile will appear.</li>
    <li>Patient profiles are organized into tabs:
    <ul>
        <li>Summary - display a summary of information; contains various patient functions</li>
        <li>Results - display, add, edit and delete INR results</li>
        <li>Events - display, add, edit and delete clinically significant events</li>
    </ul></li>
</ul>

Other functionalities include the following:
<ul>
    <li>Edit Patient</li>
    <li>Analytics</li>
    <li>Export to PDF</li>
    <li>Export to CSV</li>
</ul>

<h2>Patient Profile - Editing</h2>
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/patient_profile_update.JPG">
The patient profile can also be edited, <b>with the exception of the medical record number</b>. Changing the status to inactive will disable the ability to add, edit or delete results and events. Note that the INR goal in the patient profile should not be changed for temporary changes in the goal (e.g. a lower goal for an upcoming procedure). Instead, a different INR goal can be provided when entering or editing a result.

<h2>Patient Analytics</h2>
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/patient%20analytics.JPG">
Analytics can be produced if patient has at least two results on record. The TTR is calculated using the Rosendaal
linear interpolation method. Other information includes total days on record, days within range, percent of days
within range, total number of tests, number of tests in range, and percent of test in range. The number of clinical
events is also displayed for the past 6 months, 12 months, and all time.

<h2>Export To PDF</h2>
<img src="https://github.com/xyang-github/INR_Tracker/blob/439701f979e41f5621afcab73ea15370ab092f1c/resource/screenshot/patient%20pdf.JPG">
A summary report can be saved for each patient. This report can be provided at the request of medical facilities requesting for records.

<h2>Patient Profile - Results Tab</h2>
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/patient%20results.JPG">
The Results tab will display a table of results in the database. The information displayed are Date, INR, Goal, Total Dose (in milligrams) and Comment.

The INR column will be colored depending if the result is within goal, supratherapeutic or subtherapeutic. The goal defaults to the INR goal established in the patient profile, but a different goal can be specified for any specific result.

A single click in the Comment column will display the comment in a pop-up dialog window if the cell is not empty.

A double click on any of the other columns (or an empty Comment column) will automatically produce a dialog window to update the result.

<h2>Add/Update Result</h2>
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/add%20result.JPG">
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/edit%20result.JPG">
<ul>
    <li>When adding a result to the patient’s profile, a dialog window will appear. The date is defaulted to the
        current date, but can be changed.</li>
    <li>Clicking the “No Changes” checkbox will pre-populate the dose with the most recent regimen on file. </li>
    <li>The INR goal will also default to the goal that has been entered for the patient, but a new INR can be
        specified in certain cases (e.g. a lower goal for a procedure). </li>
    <li>A comment can be entered.</li>
</ul>

<h2>Patient Profile - Events Tab</h2>
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/events.JPG">
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/add%20event.JPG">
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/edit%20event.JPG">

The Events tab will display a table of events in the database. The information displayed are Date, Clinical Event, and Comment. If more than one event is entered per date, the comment will only appear once instead of for each individual event. When editing events, only the comment can be changed. If anything else needs to be changed, it is best to delete the event and re-enter with the updated information.

<h2>Indications</h2>
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/indication.JPG"><br>
Displays all the indications entered. Indications can be added, edited or deleted from this window. It is best to avoid abbreviations (e.g. afib, dvt, pe). It is best to denote treatment versus prophylaxis in parentheses. For example: pulmonary embolism (treatment)" and "pulmonary embolism (prophylaxis)."

<h2>Events</h2>
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/event_list.JPG"><br>
Displays all the events entered. Events can be added, edited or deleted from this window.

<h2>Clinic Summary</h2>
<img src="https://github.com/xyang-github/INR_Tracker/blob/60718fce2ce0302d0191273bcf5c0e49daa4976c/resource/screenshot/clinic%20report.JPG"><br>
A clinic report can be generated with certain metrics. These metrics can be toggled between All patients, Active patients and Inactive patients. The information can also be exported to a PDF format if desired.
