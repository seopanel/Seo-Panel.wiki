### Copy template changes from classic to simple theme

    cd seopanel/themes

    cp -r classic/views/* simple/views/


### Export language tables from translator

`texts`
`translators`
`languages`

### Copy changes from upgrade.sql to seopanel.sql

### Remove texts changes from upgrade.sql

### copy Quick web proxy plugin before creating seo panel zip file

### add old seo panel version in file

seopanel/install/install.class.php   +545

### Remove .git files

    rm -rf `find . -iname ".git*"`