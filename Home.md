## Welcome to the SDP-Not-Discovery wiki!

### **Software Design and System Architecture**
### **Software Design**
We were tasked with the development of a mobile application and website for viewing and managing patient data. The platform (in this context platform refers to the mobile or web application) has two users, doctors, and patients respectively. The platform is designed to help doctors see the medical history of their patients while patients can book an appointment with the doctor of their choice for any medical issues they may be experiencing. When a patient books an appointment with a particular doctor, the doctor will be able to accept or reject this appointment. If the doctor rejects an appointment the patient will be notified immediately, and he/ she can either reschedule the appointment or find another doctor on the platform. If the doctor accepts the appointment, the patient will be notified and once the appointment has taken place, the doctor can generate an appointment form. This appointment form will include the patients name, disease/ medical history, medication administered, date of the appointment, consultation notes and treatment costs, etc. These appointment forms get stored in the database along with patients’ personal information. The patient will be able to see any prescribed medication or important notes from the appointment can book for a check-up if necessary.

### **System Architecture**
Doctors will be able to log into the app from their smartphones or log into the website from their laptop / desktop and enter relevant information about their patients. If the doctor were to enter the incorrect user credentials, he/ she will be denied access to the system. A doctor who is not registered on the platform, will be able to register by entering their respective name, age, field of specialization (i.e. optometrist, dentist, surgeon, etc.), qualifications, years of experience, email address and password. Once logged in a doctor will be able to see their last appointment and any upcoming appointments on the home page of the platform. Doctors also have the ability to continually update the progress of a patient on the system by entering the latest medical data of their patients. This information is then saved on the system (i.e., in the database), and will be stored for the perusal of doctors for their future cases. For example, if a patient comes for a follow-up routine or check-up, doctors can immediately check up on their medical history and provide the necessary medical treatments. 
Not Discovery is also designed to help patients find doctors to assist them with any medical issues they may be experiencing. Patients will be able to login with their respective email address and password. If the patient were to enter the incorrect user credentials, he/ she will be denied access to the system. A patient who is not registered, can register on the app by entering their respective name, age, identification number, place of residence (some address field), email address, field for pre-existing medical conditions and password. Once in the system patients will be able to view their previous appointments with a doctor, book for a new appointment and keep track of their recovery process if they are fighting a serious disease / illness.


### **Some of our feature include:**
* Doctor login / registration
* Patient login / registration 
* All user information is stored securely in the database
* Password hashing for extra security
* A welcome page for doctors where they can see notes from their last appointment and any upcoming appointments
* A welcome page for patients where they can see upcoming appointment they have booked with a doctor 
* Doctors have the ability to generate an appointment form on the platform
* Patients have the ability  to booking an appointment with a doctor of their choice for a particular medical issue they may be experiencing
* Doctors have the ability to show they availability over a certain period of time and specify if they would like to consult with patients for one hour or half an hour basis
* Displaying a list of upcoming appointments on the home page for a doctor and patient
* Implementation of doctors appointment form to the appointments that a patient makes
* An "Appointment History" where doctors and patients can view a list of recent appointments 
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
