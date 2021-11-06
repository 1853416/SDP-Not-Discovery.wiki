## Welcome to the SDP-Not-Discovery wiki!

### **Software Design and System Architecture**
### **Software Design**
We were tasked with the development of a mobile application and website for viewing and managing patient data. The platform (refers to the mobile or web application) has two users, doctors, and patients respectively. The platform is designed to help doctors see the medical history of their patients and treat patients while patients can book an appointment with the doctor of their choice for any medical issues they may be experiencing. When a patient books an appointment with a particular doctor, the doctor will be able to accept or cancel this appointment. If the doctor cancels an appointment the patient will be notified immediately via email, and he/ she can either reschedule the appointment or find another doctor on the platform. Patients can also cancel an appointment and the doctor will be notified. If the doctor accepts the appointment, and once the appointment has taken place, the doctor can then generate an appointment form. This appointment form will include the patients name, medication administered, date of the appointment, consultation notes, etc. These appointment forms get stored in the database. The patient and doctor will be able to see this appointment form under their respective appointment history tab and the patient can book for a check-up if necessary. If an appointment has been missed the doctor can update the status of an appointment and the patient will be notified via email regarding this missed appointment.

### **System Architecture**
Doctors can log onto the platform and view a list of their upcoming appointments. If the doctor enters the incorrect user credentials (either their email address or password), he/ she will be denied access to the system. A doctor who is not registered on the platform, will be able to register by entering their respective name, phone number, identification number, field of specialization (i.e., optometrist, dentist, surgeon, etc.), qualifications, years of experience, email address and password. Once logged in a doctor can view upcoming appointments, view their appointment history, or update their availability. Doctors can update the days they are available to consult with patients. Here doctors can indicate their available working days, working hours and if they want to consult in 30-minute or 60-minute intervals. Doctors can also continually update the progress of a patient on the system by entering the latest medical data of their patients on an appointment form. This information is then saved in the database and will be stored for the perusal of doctors for their future cases. For example, if a patient comes for a follow-up routine or check-up, doctors can immediately check up on their medical history using their appointment history and provide the necessary medical treatments. 

Not Discovery is also designed to help patients find doctors to assist them with any medical issues they may be experiencing. Patients can login with their respective phone number and password, if the incorrect user credentials are used, he/ she will be denied access to the system. A patient who is not registered, can register on the platform by entering their respective name, phone number, identification number, email address, and password. Once in the system patients will be able to view their upcoming appointments with a doctor, book for a new appointment and keep track of their recovery process if they are fighting a serious disease / illness by viewing their appointment history. Patients can book an appointment with a specific doctor by selecting a suitable date and a specialist. The patient can then choose from a list of specialists in this field and select a time slot. Once the booking is confirmed, this appointment will appear in the list of the patients upcoming appointments and the relevant doctor will be notified of this appointment.


### **Some of our feature include:**
* A welcome page where a user can specify if they are a patient or a doctor
* Doctor login / registration
* Patient login / registration 
* All user information is stored securely in the database
* Password hashing for extra security
* A home page for doctors where they can see notes from their last appointment and any upcoming appointments
* A home page for patients where they can see upcoming appointment they have booked with a doctor 
* Doctors have the ability to generate an appointment form on the platform
* Patients have the ability  to booking an appointment with a doctor of their choice for a particular medical issue they may be experiencing
* Doctors have the ability to show they availability over a certain period of time and specify if they would like to consult with patients for one hour or half an hour basis
* Displaying a list of upcoming appointments on the home page for a doctor and patient
* Implementation of doctor’s appointment form so that this form can later be viewed under appointment history on the patient and doctors side
* An "Appointment History" where doctors and patients can view a list of previous appointments with the respective appointment form
* When a booking has been made, a message is sent to the doctor and the patient in the form of an email
* Doctors and patients have the ability to cancel an appointment 
* Doctors and patients are notified when an appointment has been missed
* Implementation of a "forget password" feature
* Users can reset their password if necessary
* Settings page for the users convenience 
* Additions to the setting page include: viewing personal information, privacy policy, reset password and a logout function
* Help page in case user is in need of extra assistance or online support
* Improvements to user interface and overall design of both the app and the website


**For more information please see our project document:**
https://github.com/1853416/SDP-Not-Discovery/blob/main/Project%20Document/Project%20Document.pdf


**For more details and to track our progress, please see:**
https://tree.taiga.io/project/kineta-mobile-patient-tracker/timeline
