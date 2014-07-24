There are several settings required to get DS Solr up and running. 

Open this file: /craft/config/general.php and add the following configurations:

`'dssolrHost' => 'your-host'`
Usually this is 'localhost', this is a **required** setting.

`'dssolrPort' => 8080`
Usually this is 8080, this is a **required** setting.

`'dssolrPath' => '/solr/your_collection/'`
With the default SOLR setup this is '/solr/collection1/', this is a **required** setting.

`'dssolrSectionIdField' => 'your_section_id_field'`
**Optional**, defaults to: 'section_id_i'.

`'dssolrLocaleField' => 'your_locale_field'`
**Optional**, defaults to 'locale_s'.

`'dssolrIndexStepSize' => 5`
**Optional**, defaults to 5.