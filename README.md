# Advanced-Python-Mailer
Automate sending personalized emails with attachments using Python. This project is perfect for bulk emailing, report distribution, or personalized notifications.

/////Prerequisites/////

Python 3.x
Libraries: pandas, smtplib, email (built-in), getpass
Gmail account with 2-Step Verification enabled
Gmail App Password (16 characters)

/////CODE////

import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from email.mime.base import MIMEBase
from email import encoders
import pandas as pd
import os
import getpass
from datetime import datetime

# 1️⃣ Email account
sender_email = "your_email@gmail.com"
password = getpass.getpass("Enter your Gmail App Password (16 characters): ")

# 2️⃣ Load recipients CSV
recipients_df = pd.read_csv("recipients.csv")

# 3️⃣ Prepare log file
log_file = "email_log.csv"
if not os.path.exists(log_file):
    pd.DataFrame(columns=["timestamp", "name", "email", "status", "error"]).to_csv(log_file, index=False)

# 4️⃣ Connect to Gmail SMTP server
server = smtplib.SMTP('smtp.gmail.com', 587)
server.starttls()
server.login(sender_email, password)

# 5️⃣ Loop through recipients
for index, row in recipients_df.iterrows():
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    try:
        # Create email
        msg = MIMEMultipart()
        msg['From'] = sender_email
        msg['To'] = row['email']
        msg['CC'] = row.get('cc_email', '')
        msg['Subject'] = f"Hello {row['name']}! Your Personalized Email"

        # HTML body with personalization
        body_html = f"""
        <html>
          <body>
            <h2 style='color:blue;'>Hi {row['name']}!</h2>
            <p>This is a <b>personalized email</b> sent using Python automation.</p>
            <p>Best regards,<br>Keez</p>
          </body>
        </html>
        """
        msg.attach(MIMEText(body_html, 'html'))

        # Attach file if exists
        attachment_file = row.get('attachment', '')
        if pd.notna(attachment_file) and os.path.exists(attachment_file):
            with open(attachment_file, 'rb') as f:
                part = MIMEBase('application', 'octet-stream')
                part.set_payload(f.read())
            encoders.encode_base64(part)
            part.add_header('Content-Disposition', f'attachment; filename={os.path.basename(attachment_file)}')
            msg.attach(part)

        # Combine all recipients
        all_recipients = [row['email']]
        if pd.notna(row.get('cc_email')): all_recipients.append(row['cc_email'])
        if pd.notna(row.get('bcc_email')): all_recipients.append(row['bcc_email'])

        # Send email
        server.sendmail(sender_email, all_recipients, msg.as_string())
        print(f"✅ Email sent successfully to {row['name']} ({row['email']})")

        # Log success
        pd.DataFrame([[timestamp, row['name'], row['email'], "Success", ""]], columns=["timestamp", "name", "email", "status", "error"]).to_csv(log_file, mode='a', header=False, index=False)

    except Exception as e:
        print(f"❌ Failed to send email to {row['email']}: {e}")
        pd.DataFrame([[timestamp, row['name'], row['email'], "Failed", str(e)]], columns=["timestamp", "name", "email", "status", "error"]).to_csv(log_file, mode='a', header=False, index=False)

# 6️⃣ Close server connection
server.quit()
print("\nAll emails processed. Check email_log.csv for details.")

/////Features of this Advanced Script/////

1.Secure password input → no password stored in code
2.Personalized HTML emails → each recipient sees their name
3.Individual attachments per recipient
4.CC and BCC handled automatically
5.Logging to CSV → tracks success/failure and errors with timestamp
6.Error handling → script continues even if one email fails
7.Fully scalable for hundreds of recipients
