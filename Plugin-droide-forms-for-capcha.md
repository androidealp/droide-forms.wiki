
This plugin is an example of how to extend the droide-forms.

Firstly you create a plugin for droideforms plugins\droideforms\captcha\capcha.php
The plugin will make your custom captha to working your forms.

* onDroideformsInit = Init your Trigger image capcha in $this->generateImage()
* $this->generateImage() = your custom method for make capcha
* onDroideformsAddvalidate = Trigger for to create your custom validate.

```php
<?php

defined('_JEXEC') or die ();

class plgDroideformsCaptcha extends JPlugin{

  public function __construct(&$subject, $config)
  {

    parent::__construct($subject, $config);

  }

  ///// trigger initialice your system
  public function onDroideformsInit()
  {
    $app = JFactory::getApplication();
    $input = $app->input;
    $getimageurl = $input->get('imgjpg',0,'INT');

    if($getimageurl && $app->getName() == 'site'){
      header("Content-Type: image/jpeg");
      $img = $this->generateImage();
      imagejpeg($img);
      exit;
    }else{
        return ;
    }


  }

   /// trigger add valdiate
  public function onDroideformsAddvalidate($post, $validFiltros, &$errors, &$log)
  {
    $session = JFactory::getSession();
    $get_text = $session->get('imgcpt');
    if($get_text != $post['capcha']){
      $errors[] = 'O campo de Captha está incorreto tente novamente.';
    }

  }

 // generate new image
  private function generateImage()
  {

    $session = JFactory::getSession();

                          //largura / altura
     $img = imagecreate(120,40);

     $word = substr(str_shuffle("AaBbCcDdEeFfGgHhJjKkMmNnPpQqRrSsTUuVvYyXxWwZz23456789"),0,4);
     $session->set('imgcpt', $word);
//rgb(168, 181, 255)
     $bgc = imagecolorallocate($img, 168, 181, 255);
     $textcolor  = imagecolorallocate($img, 0, 0, 0);
     imagefilledrectangle($img, 0, 0, 200, 50, $bgc);
     //imagestring($img, 36, 75, 15, $word, $tc);
     imagettftext($img, 19, 20, 30, 40, $textcolor, 'templates/system/images/opensans.ttf',$word);

     return $img;

  }

}

```

In your custom html forms in templates\[theme]\html\mod_droideforms\customform.php, insert the tag image.

```html

<img src="index.php?imgjpg=1" class="mycustomclass" />

```

And send symply tests!

Obs: If your extension is not work, set $log the method and view in console.log the return:

```php

public function onDroideformsAddvalidate($post, $validFiltros, &$errors, &$log)
  {
    ///....
    if(error || info || warning){
      $log[] = 'Mey error or info here!';
    }
  ///....
}

```




