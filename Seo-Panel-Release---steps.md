### Copy template changes from classic to simple theme

cd seopanel/themes

cp -r classic/views/* simple/views/


### Export language tables from translator

`texts`
`translators`
`languages`

change following line, if exists

/*!40101 SET NAMES utf8mb4 */;

/*!40101 SET NAMES utf8 */;


### Copy changes from upgrade.sql to seopanel.sql

### Remove texts changes from upgrade.sql

### add old seo panel version in file

seopanel/install/install.class.php   +545

### copy Quick web proxy plugin & seo diary plugin before creating seo panel zip file

    `cd seopanel_code/`

    `mkdir version.5.1.0`

    `cd version.5.1.0/`

    `git clone https://github.com/seopanel/Seo-Panel.git`

    `cp -r Seo-Panel/ seopanel`

    `cd seopanel/`

    `rm data/sp.sql data/test.php CLAUDE.md`

    `cd plugins/`

    `git clone https://github.com/seopanel/SeoDiary.git`

    `git clone https://github.com/seopanel/QuickWebProxy.git`

    `cd ../`

### Remove .git files

    rm -rf  `find . -iname ".git*"`

### Testing

    `cd /opt/lampp/htdocs/`

    `rm -rf seopanel;cp -r seopanel_code/version.5.1.0/seopanel/ .;chmod 666 seopanel/config/sp-config.php;chmod -R 777 seopanel/tmp/`