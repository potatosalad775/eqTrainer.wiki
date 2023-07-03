Thank you for showing interest on Localizing eqTrainer project!
on this page, I will try to explain several things you should know while localizing this project.

## Localization
eqTrainer manages entire Strings in single .yaml file located in /assets/translations/.

If you're done translating [en.yaml file](https://github.com/potatosalad775/eq_trainer/blob/master/assets/translations/en.yaml), then it's pretty much done.  

although, several changes need to be made on project source code. so If you send me your translated .yaml file to transaction@kakao.com, I will make sure to add it to the project.

Of course, if you're familiar with Flutter - then you can always make a Pull Request. :)

## Things you should know

### Syntax of .yaml

yaml file contain String data as a 'pair' of 'key' and 'value'. 

each one of them are encapsulated with double quotation marks ("), and connected with single colon. (:)

* the 'key' - positioned before colon (:) - these are written with STRONG CASES with UNDERBAR. don't translate these.
* the 'value' - positioned after colon (:) - these are the one you should translate.

each pairs are distinguished with comma. (,) 

```yaml
ex) 
"NAME_APPLE_EN" : "Apple",
"NAME_APPLE_KR" : "사과",
```

### String with Parameter

Some strings contain parameters. These parameters should not be modified during the translation process because they will be replaced with the values used in the application.

A parameter consists of an uppercase string starting with an underscore and encased in curly braces.

```yaml
ex) 
"TIME_EN" : "The current time is {_TIME}"
"TIME_KR" : "현재 시각은 {_TIME}입니다."

// DO NOT TRANSLATE PARAMETERS! = {_TIME}
```

### Multi-Line 

If the string to be translated becomes too long, you can divide it into multiple lines with 'Enter Key' - like what you would normally do in Word Processor - instead of having to make it a single line. 

However, the application will ignore the 'newline with Enter Key', so it will look like as if it were a single sentence.

To express line breaks explicitly within application, use the (\n) symbol without parentheses. For more information, see the en.yaml file.

```yaml
ex1)
"LONG_TEXT_1" : 
  "Looooooooooooo
  oooooooooooong",
-> output)
Looooooooooooooooooooooooong

ex2)
"LONG_TEXT_2" : 
  "Looooooooooooo
  \noooooooooooong",
-> output)
Looooooooooooo
oooooooooooong

ex3)
"LONG_TEXT_3" : 
  "Looooooooooooo
  \n\noooooooooooong",
-> output)
Looooooooooooo

oooooooooooong
```