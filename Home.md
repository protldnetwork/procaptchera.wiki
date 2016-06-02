Welcome to the ProCaptchera wiki!

> ### :droplet: :droplet: :droplet: :droplet: :droplet:

### **NOTICE:** This Wiki isn't active, and not easy-to-read (ETR) - so we recommend you to read the "README.pdf" file instead of this Wiki. :+1: 

### 1. INTEGRATION:
You can easily integrate “ProCaptchera” with your scripts, it’s not really hard  Just follow these simple instructions.
Example of integration:
1. Copy the contents of the “ProCaptchera” script into your script directory (folder) – the files which should be copied into your script directory (folder) are:
 /procaptchera.php
 /functions/formimage.php
 /functions/image.php
 /functions/math.php
2. After that, open the PHP file in-where you want to integrate it with “ProCaptchera” (for example: signup.php).
3. Let’s include the main script of “ProCaptchera” with the example (signup.php) – so add this code just after <?php `<?php include('procaptchera.php'); ?>`
4. OK, until now we’re fine after including “ProCaptchera” with the example (signup.php).
5. Now, open “procaptchera.php” and:
Find: `procaptchera_SelectCaptcha(0, 1);`
Replace it with: `//procaptchera_SelectCaptcha(0, 1);`
And by this way, we added two / to comment this part of the file.
Also, find: `<form method="POST" action="functions/math.php">`
And replace with: `<form method="POST" action="signup.php">`
And find: `<form method="POST" action="functions/formimage.php" onsubmit="checkForm(this);">`
And replace with: `<form method="POST" action="signup.php" onsubmit="checkForm(this);">`
We used “signup.php” in the “action” because this is our example.
6. Save “procaptchera.php” .
7. Again, open the example (signup.php) and add this line in the place where you want the Captcha to appear: `procaptchera_SelectCaptcha(0, 1);`
Also, in the PHP code of the “signup.php” add the following: 

`<?php `
`if(!isset($_POST['captcha'])) { `
`echo "[API_error]: came from *direct_access* while required is *form_access*"; `
`die(); `
`} `
`session_start(); `
`if($_POST['captcha'] != $_SESSION['digit']) {`
`die("Sorry, the CAPTCHA code entered was incorrect!");`
`} else { `
`echo "Correct Captcha!"; `
`} `
`session_destroy(); `
`?>`

And: `<?php session_start();`
`echo "You entered ".htmlentities($_POST['answer'])." which is ";`
`if ($_SESSION['answer'] == $_POST['answer'] ) { echo 'Correct!'; } else { echo 'Wrong. We expected '.$_SESSION['answer']; }`
`?>`

This wasn’t hard, right? We just finished the simple integration steps  .
Don’t forget to save your file (signup.php as example) after finishing up with everything ;) .