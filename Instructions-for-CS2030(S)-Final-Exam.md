**The Final Exam will be held on Mon, 30 Nov 2020, from 5pm to 7pm (Singapore Time).** This will be synchronous, ie. everyone will start and end at the same time (except those who have been granted extra time).

You will use the Fedora-SoC ISO for the Final Exam. This is still the best choice: it is secure, and automates many tasks for students and instructors. For proctoring, you will set up a separate laptop or phone that allows the invigilator to monitor you via Zoom. See [Proctoring Protocol](https://mysoc.nus.edu.sg/academic/e-exam-sop-for-students/#_proctoring_protocol). The Fedora-SOC ISO <u>does not have Zoom</u>, and is only meant to display the exam questions and accept your answers. On this Zoom device, also set up Microsoft Teams as a backup, in case Zoom fails.

This Zoom device also functions as a communication tool with your invigilator. <u>Thus, please enable audio so that you can hear announcements</u>. If you wish to ask questions, use Zoom chat to privately message your invigilator.

**The Fedora-SOC ISO automates the following tasks:**
1. Connects you via VPN to the SOC network, and to your usual PE node.
2. Periodically backs up your files to your PE node (so that in case of hardware/network failure, you may resume your work with minimal loss).
3. Performs screen capture (so you don't have to use ffmpeg or VLC).
4. Displays the exam questions, and allows you to browse Java docs.
5. Allows you to type in your answers into one or more text files, via the editor.
6. Allows you to check the exam time that has elapsed.
7. Uploads all your files and the screen capture video when the exam is over (you need to trigger this manually).
8. Uploads them to a Gmail account for redundancy.
9. Displays a QR code as confirmation of a successful upload (you should take a picture of this QR code, for troubleshooting if necessary).

The Fedora-SOC ISO does not use your webcam, and thus you need to set up a Zoom device for proctoring and for communication. Also, it does not save any files on your laptop; instead, it saves them on your PE node.

# Fedora-SoC Exams

We have created a short video below to go through the downloading and a tour of the Fedora-SoC environment:
[![Fedora SoC Exams](https://i.imgur.com/wLwMLAi.png)](https://www.youtube.com/watch?v=5TswSEwt0x8)

## Exam-V1 Downloads
You have to use the latest version of the Exam ISO, download below.
Please refer to [Creating the Fedora SoC bootable USB Stick](https://github.com/nus-cs2030/2021-s1/wiki/Creating-the-Fedora-SoC-bootable-USB-Stick) if needed.

* [PC Exam-V1](https://drive.google.com/file/d/1umCwbgKgHP2R1lOCHvkaSfWDst89XayZ/view?usp=sharing)
* [MAC Exam-V1](https://drive.google.com/file/d/18JihNlKoekZgXM2GVww2_AjKaoi5NrqV/view?usp=sharing)

## Before the Final Exam
1. Read the [NUS Computing E-Exam Standard Operating Procedure (SOP).](https://mysoc.nus.edu.sg/academic/e-exam-sop-for-students/)
2. Prepare a thumb drive to install the Fedora-SOC ISO.
3. If the Fedora-SOC ISO has problems using your Macbook wifi, please borrow a USB wifi dongle from the School.
4. Obtain all other equipment you may need, such as USB hub, USB Type C adaptor, etc. The School will not provide.
5. **Participate in the Mock Exam on Fri, 20 Nov at 4pm**, which is a "full-dress rehearsal", simulating the actual exam condition. This will take approx 20 mins. You will answer some questions, but they won't count towards your final grade.
6. If you need help to set all these up, please attend a Help Clinic on Wed 18 Nov (exact time to be announced in Luminus).

## On the day of the Final Exam
1. Setup all the necessary equipment and start the Zoom session around 4.30pm. The invigilator will take attendance. You will need to show your Student Card on Zoom.
2. Boot into the Fedora-SOC ISO, adjust the font size, login to VPN, but stop at the step to connect to your PE node. 
3. Your PE node will only open at 5pm, so you cannot connect any earlier. Wait for your invigilator to give you the go-ahead to login.
4. Take the exam.
5. Use Zoom chat to communicate with your invigilator.
6. Listen out for any announcements on Zoom audio.
7. When you have finished, manually trigger the "end-pe" process, which will perform the uploads of your files.
8. Wait for the confirmation QR code. Take a picture of the QR code, for troubleshooting.
9. **If you do not see the QR code, do not power down your laptop!!** It is busy attempting to upload your files, which may take a while due to network congestion. Please be patient.
10. In case of any hardware/network/software failures, immediately inform your invigilator, who will advise you what to do. Do not panic. In case Zoom fails, use Microsoft Teams (on your phone).

# Best wishes for your final exam!