Erreur lors de l'envoi de l'e-mail : SMTP connect() failed. https://github.com/PHPMailer/PHPMailer/wiki/TroubleshootingSMTP server error: Failed to connect to server SMTP code: 10060 Additional SMTP info: Une tentative de connexion a échoué car le parti connecté n’a pas répondu convenablement au-delà d’une certaine durée ou une connexion établie a échoué car l’hôte de connexion n’a pas répondu



```
$mail = new PHPMailer();`
        `$mail->IsSMTP();`
        `$mail->SMTPAuth = false; // Désactiver l'authentification`
        `$mail->Host = "***"; // Adresse de votre serveur SMTP`
        `$mail->Port = 25; // Port SMTP de votre serveur SMTP`
        `$mail->SMTPAutoTLS = false;
```

## server error: Called RSET without being connected
Since this page contained very little troubleshooting information I'll add that we encountered this error when the root cause was validation of the certificate when using `$mail->SMTPSecure = 'tls'`.