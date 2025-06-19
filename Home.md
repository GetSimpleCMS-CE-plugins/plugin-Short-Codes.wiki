# Welcome to the Short-Codes wiki!

Allows `theme_functions`, simple Components and file includes to be used in Page main content area.

![image](https://github.com/user-attachments/assets/9522573d-9598-4052-9543-acd8dcac2e60)

These can be used in code-editor or wysiwyg:
![image](https://github.com/user-attachments/assets/8305b5a1-f89d-43e9-b99a-034f00f257e9)

or
![image](https://github.com/user-attachments/assets/e92abcb6-05d4-4885-8e7e-dbba0818cdca)

Would output as:
![image](https://github.com/user-attachments/assets/724185f4-2b6d-4df4-862b-fc205593ca64)


***
### Would you like to hide this plugin from the Page sidebar menu?
Add the following in _Website Settings > White Label Options > Custom Header CSS/Scripts_:
```
<style>
	#sb_ShortCodes{display:none;}
</style>
```

***
### Known issues:
In WYSIWYG mode, having double quotes around Function Parameters may break do to ckEditors built in filters.

Removing quotes will allow these to work.

Example:

Change this `<p><img src="[% get_data_uploads filename="my-logo.png" %]" width="50px" /></p>`

To this `<p><img src="[% get_data_uploads filename=my-logo.png %]" width="50px" /></p>`

Note the `" "` have been reomved from `my-logo.png`
