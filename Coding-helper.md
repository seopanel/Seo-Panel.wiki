
1) Normal add/edit/delete,change status seo panel **base code controller** file => `controllers/social_media.ctrl.php`

2) Normal add/edit/delete,change status seo panel **base code index** file => `social_media.php`

3) Normal add/edit/delete,change status seo panel **plugin code controller** file => `plugins/CaptchaBypass/cb_manager.ctrl.php`

4) Debug crawling 

```php
                        $debugFile = SP_TMPPATH . "/test.html";
			$handle = fopen($debugFile,"w");
			echo fwrite($handle, $smContentInfo['page']);
			fclose($handle);
			exit;
			
			$handle = fopen($debugFile, "r");
			$smContentInfo['page'] = fread($handle, filesize($debugFile));
			fclose($handle);
```
