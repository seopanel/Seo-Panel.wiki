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
step 1

    `cd seopanel_code/`

step 2

    `mkdir version.5.1.0`

step 3

    `cd version.5.1.0/`

step 4

    `git clone https://github.com/seopanel/Seo-Panel.git`

step 5

    `cp -r Seo-Panel/ seopanel`

step 6

    `cd seopanel/`

step 7

    `rm data/sp.sql data/test.php CLAUDE.md`

step 8

    `cd plugins/`

step 9

    `git clone https://github.com/seopanel/SeoDiary.git`

step 10

    `git clone https://github.com/seopanel/QuickWebProxy.git`

step 11

    `cd ../`

step 12

### Remove .git files

    rm -rf  `find . -iname ".git*"`

### Testing

    `cd /opt/lampp/htdocs/`

step 2

    `rm -rf seopanel;cp -r seopanel_code/version.5.1.0/seopanel/ .;chmod 666 seopanel/config/sp-config.php;chmod -R 777 seopanel/tmp/`