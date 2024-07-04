When i am trying same domain smtp details email sent successfully. but when i am trying different domain smtp then i am getting below issue:
2024-07-04 06:31:44 Connection: opening to smtp.gmail.com:587, timeout=300, options=array()
2024-07-04 06:31:44 Connection failed. Error #2: stream_socket_client(): Unable to connect to smtp.gmail.com:587 (An attempt was made to access a socket in a way forbidden by its access permissions) [D:\InetPub\vhosts\PHPMailer\vendor\phpmailer\phpmailer\src\SMTP.php line 397]
2024-07-04 06:31:44 SMTP ERROR: Failed to connect to server: An attempt was made to access a socket in a way forbidden by its access permissions (10013)
SMTP connect() failed. https://github.com/PHPMailer/PHPMailer/wiki/Troubleshooting
Array ( [state] => [message] => Unable to send email. Please check the error SMTP connect() failed. https://github.com/PHPMailer/PHPMailer/wiki/TroubleshootingSMTP server error: Failed to connect to server SMTP code: 10013 Additional SMTP info: An attempt was made to access a socket in a way forbidden by its access permissions ) 

For example : website domain name is segnant.com and i am using info.segnant.com in smtp details then email sent successfull But if i am tring gmail or any other domain smtp then its not working .