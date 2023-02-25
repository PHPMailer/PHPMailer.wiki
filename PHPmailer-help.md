Hello.
About ten years ago I made a web site for a friend. But now the server does not support the 
mail-form-php that we used to email the customer’s information. So now I am trying to use phpmailer. It is a mess so I am hoping some one can help me clean it up. Thanks in advance!
Metalchipper



I am unsure what to fill in the “blanks” with.   Now ……


I uploaded Composer into the server and added the below line.

Added this on the server …..in the composer.json file
added:
"phpmailer/phpmailer": "^6.7.1"

I have the phpmailer.php in the /vender/phpmailer/phpmailer/phpmailer.php on the server

I called the server, and they said I should use port 587

On my browser, upon “submit” I get this
 
Error 404 - Not Found
The document you are looking for may have been removed or re-named. Please contact the web site owner for further assistance.

From the program Visual Studio Code : this
Not Found
The requested URL was not found on this server.
________________________________________
Apache/2.4.54 (Win64) OpenSSL/1.1.1p PHP/8.2.0 Server at localhost Port 80



This is from the top and bottom of the form, FROM THE HTML WEB PAGE:
</p>
        <form method="post" form action="../_phpmailer/phpmailer/phpmailer.php" enctype="multipart/form-data">
          <input type="hidden" name="referer" value="3contact.html" />
          <input type="hidden" name="required" value="firstname,lastname,streetaddress,city,state,zip, phonenumber,email" />
          <input type="hidden" name="print_config" value="title,sort" />
          &nbsp;
          <table class="border" width="92%" border="0" cellpadding="0" cellspacing="0" bgcolor="#EAEAEA">
               
              <td width="4" rowspan="38" bgcolor="#FFFFFF">&nbsp;</td>
              <td width="120" nowrap bgcolor="#EAEAEA">&nbsp;</td>
              <td width="4" bgcolor="#EAEAEA">&nbsp;</td>
              <td width="120" nowrap bgcolor="#EAEAEA"><strong>Order Form</strong></td>
              <td width="23" bgcolor="#EAEAEA">&nbsp;</td>
              <td width="120" nowrap bgcolor="#EAEAEA"><SCRIPT LANGUAGE="JavaScript"> 
if (window.print) {
document.write('<form><input type=button name=print value="Print this page" onClick="window.print()"></form>');
}
[From the end of the form]

  <tr>
              <td nowrap bgcolor="#EAEAEA"><input type="reset" name="button2" id="button2" value="Reset Form"></td>
              <td bgcolor="#EAEAEA">&nbsp;</td>
              <td nowrap bgcolor="#EAEAEA">&nbsp;</td>
              <td bgcolor="#EAEAEA">&nbsp;</td>
              <td nowrap bgcolor="#EAEAEA"><input type="submit" name="button" id="button" value="Order Now"></td>
            </tr>
          </table>
        </form>

THIS IS THE PHPMAILER

<?php
 
/**
 * PHPMailer simple contact form example.
 * If you want to accept and send uploads in your form, look at the send_file_upload example.
 */

//Import the PHPMailer class into the global namespace
use PHPMailer\PHPMailer\PHPMailer;


require vendor/autoload.php


 (array_key_exists('to', $_POST)) {
    $err = true;
    $msg = '';
    $email = '';
    //Apply some basic validation and filtering to the subject
    if (array_key_exists('required', $_POST)) {
        $subject = substr(strip_tags($_POST['required']), 0, 255);
    } else {
        $subject = 'No subject given';
    }
    //Apply some basic validation and filtering to the query
    if (array_key_exists('query', $_POST)) {
        //Limit length and strip HTML tags
        $query = substr(strip_tags($_POST['query']), 0, 16384);
    } else {
        $query = '';
        $msg = 'No query provided!';
        $err = true;
    }
    //Apply some basic validation and filtering to the name
    if (array_key_exists('name', $_POST)) {
        //Limit length and strip HTML tags
        $name = substr(strip_tags($_POST['name']), 0, 255);
    } else {
        $name = '';
    }
    //Validate to address
    //Never allow arbitrary input for the 'to' address as it will turn your form into a spam gateway!
    //Substitute appropriate addresses from your own domain, or simply use a single, fixed address
    if (array_key_exists('to', $_POST) && in_array($_POST['steve@xxemailxx.com'],  true)) {
        $to = $_POST['steve@xxemailxx.com'] . 'http://www.xxwebsitexx.com';
    } 
    //Make sure the address they provided is valid before trying to use it
    if (array_key_exists('email', $_POST) && PHPMailer::validateAddress($_POST['email'])) {
        $email = $_POST['email'];
    } else {
        $msg .= 'Error: invalid email address provided';
        $err = true;
    }
    if (!$err) {
        $mail = new PHPMailer();
        $mail->isSMTP();
        
        $mail->Host = 'mail.xxwebsitexxx.com';
        $mail->SMTPAuth = true;
        $mail->Username = 'steve@xxxemailxx.com';
        $mail->Password = 'xxxxxx';		____**Note: the server support suggested to add the password**____
        $mail->SMTPSecure = 'ssl';		____**Note  And use ssl**____
        $mail->Port = 587;			____**Note  And use this port number**_____ 
        $mail->CharSet = PHPMailer::CHARSET_UTF8;
        //It's important not to use the submitter's address as the from address as it's forgery,
        //which will cause your messages to fail SPF checks.
        //Use an address in your own domain as the from address, put the submitter's address in a reply-to
        $mail->setFrom('3contact.html', (empty($name) ? 'referer' : $name));
        $mail->addAddress($to);
        $mail->addReplyTo($email, $name);
        $mail->Subject = 'Contact / Order: ' . $subject;
        $mail->Body = "Contact form submission\n\n" . $query;
        if (!$mail->send()) {
            $msg .= 'Mailer Error: ' . $mail->ErrorInfo;
        } else {
            $msg .= 'Message sent!';
        }
    }
} ?>


