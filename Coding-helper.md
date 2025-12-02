
1) Normal add/edit/delete,change status seo panel **base code controller** file => `controllers/social_media.ctrl.php`

2) Normal add/edit/delete,change status seo panel **base code index** file => `social_media.php`

3) Normal add/edit/delete,change status seo panel **plugin code controller** file => `plugins/CaptchaBypass/cb_manager.ctrl.php`

4) Debug crawling 

```php
                        $debugFile = SP_TMPPATH . "/test.html";
			$handle = fopen($debugFile,"w");
			fwrite($handle, $smContentInfo['page']);
			fclose($handle);
			exit;
			
			$handle = fopen($debugFile, "r");
			$smContentInfo['page'] = fread($handle, filesize($debugFile));
			fclose($handle);
```
5) Created & updated columns in table by with out updating the values

```php
ALTER TABLE `nl_subscribers`
  ADD COLUMN `created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP AFTER `error_code`,
  ADD COLUMN `updated` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP AFTER `created`;
```
