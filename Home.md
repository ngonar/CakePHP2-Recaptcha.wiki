# Google Recaptcha Implementation

1. Create your google recaptcha account on https://www.google.com/recaptcha/

2. Get your keys (private n public)
   * private key for your server config
   * public key for your html page (ex : login page, ...)

3. Put the keys on bootstrap
```
Configure::write('reCAPTCHA.publicKey', 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx');  
Configure::write('reCAPTCHA.privateKey', 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'); 
```
> Replace the xxx with your key

4. Download ngonarecaptcha.php on this repo, and then put the file into /app/Vendor folder.

5. Sample for login view page :


```
<script src="https://www.google.com/recaptcha/api.js" async defer></script>
<div style="text-align:center; font-size:20px; margin-top: 120px;">
<?php
    echo $this->Session->flash();
    echo $this->Form->create('User', array(
          'url' => array('controller' => 'users', 'action' => 'login')
       )
    );
?>
    <table style="width:15%; " align=center>
        <tr><td >
                <div id=loginForm style="text-align:left; font-size:20px; position:relative">
                    Username
        <?php    echo $this->Form->input('username',array('label'=>false));?>
                    <br/>
                    Password
        <?php    echo $this->Form->input('password',array('label'=>false));?>
                    <br/>

                </div>
            </td></tr>
        <tr>
            <td>
                <div class="g-recaptcha" data-sitekey="<?php echo Configure::read("reCAPTCHA.publicKey"); ?>">/div>
            </td>
        </tr>
    </table>
<br/>
<?php
    echo $this->Form->end('Login', array("data-callback"=>'onSubmit'));
?>
</div>
```

6. Controller Sample
```
public function login() {
                
        App::import('Vendor', 'Recaptcha', array('file' => 'ngonarecaptcha.php')); 
        
        $recaptchaPassed = true;
                
        $this->layout = "layout_login";

        if ($this->request->is('post')) {
            
            if ($_POST["g-recaptcha-response"]) {
                $recaptchaResp = verifyCaptcha($_SERVER['SERVER_NAME'], $_POST["g-recaptcha-response"], Configure::read("reCAPTCHA.privateKey"));
                
                if (!$recaptchaResp['success']) {
                    // server confirmed failure of recaptcha
                    $recaptchaPassed = false;

                    $this->Flash->error(__('Invalid captcha, try again'));
                }else{
                    if ($this->Auth->login()) {
                        return $this->redirect($this->Auth->redirectUrl());
                    }

                    $this->Flash->error(__('Invalid username or password, try again'));
                }   
            }
        
        }
        
        $this->set(compact('recaptchaPassed'));
        
    }
```
7. Voila you're done ! 