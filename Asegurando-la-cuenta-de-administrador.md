La cuenta de administrator es la cuenta más importante de nuestro sistema y se merece una atención especial por nuestra parte para evitarnos problemas de seguridad. Un fallo en la configuración de la misma puede poner la integridad de nuestro sistema en peligro.

Por defecto PostgreSQL instala una cuenta de administrador llamada 'postgres'. La información de esta cuenta y lo que puede hacer se puede acceder en los catálogos de sistema, <tt>pg_authid, pg_roles, pg_shadow</tt> y <tt>pg_users</tt>. Más información sobre estos catalogos se encuentra disponible en el [Capítulo 44\. System Catalogs](http://www.postgresql.org/docs/current/static/catalogs.html) de la documentación oficial.

Por defecto despues de instalar postgreSQL, la cuenta _"postgres"_ no tiene definida ninguna clave de acceso y cualquier usuario que tenga acceso a la maquina que este ejecutando PostgreSQL, podrá acceder a todas nuestras bases de datos como usuario _"postgres"_ via sockets.

Esto lo podemos comprobar viendo la información definida, por ejemplo en <tt>pg_shadow</tt> y en <tt>pg_hba.conf</tt> (Más información sobre <tt>pg_hba.conf</tt> y <tt>postgresql.conf</tt> en [Configuración básica de PostgreSQL](/node/219))

<pre>[postgres@server]~$ psql 

Welcome to psql 8.3.7, the PostgreSQL interactive terminal.

Type:  \copyright for distribution terms
       \h for help with SQL commands
       \? for help with psql commands
       \g or terminate with semicolon to execute query
       \q to quit

postgres=# SELECT * from pg_shadow;

   usename   | usesysid | usecreatedb | usesuper | usecatupd |     passwd    | valuntil | useconfig 
-------------+----------+-------------+----------+-----------+---------------+----------+-----------
 postgres    |       10 | t           | t        | t         |               |          |

(1 rows)

postgres=# \q

[postgres@server]~$ grep postgres /var/pgsql/data/pg_hba.conf
local   all         postgres                               trust

</pre>

Esta configuración por defecto puede ser un gran problema de seguridad en una máquina en la que muchos usuarios tengan acceso y tengamos bases de datos en producción ó con datos confidenciales.

Cualquier usuario con acceso a la máquina en cuestion podria acceder a PostgreSQL como usuario _"postgres"_ y tener privilegios de administrador para hacer lo que quiera con nuestras bases de datos:

<pre>usuario@server:~$ psql -U postgres
Welcome to psql 8.3.7, the PostgreSQL interactive terminal.

Type:  \copyright for distribution terms
       \h for help with SQL commands
       \? for help with psql commands
       \g or terminate with semicolon to execute query
       \q to quit

</pre>

Existen diferentes maneras de asegurar nuestra cuenta de administrador en PostgreSQL y nuestras bases de datos. A continuación teneis una manera de hacerlo que según nuestra experiencia es una de las mejores y más seguras. Implementaremos las siguientes medidas:

1.  Tener una cuenta de sistema (postgres) en el sistema operativo sin clave definida. Habrá que ser root y utilizar <tt>su - postgres</tt> para convertirse en el usuario _"postgres"_. No será posible acceder directamente al sistema como _"postgres"_ via tcp/ip
2.  El acceso mediante sockets será usado solamente por la cuenta de administrador _"postgres"_. El resto de usuarios utilizarán el protocolo tcp/ip.
3.  Cambiar los permisos del socket utilizado por PostgreSQL
4.  Utilizar el metodo de autentificación _'ident'_ para la cuenta _"postgres"_ en nuestro gestor de base de datos. De esta manera solamente el usuario postgres del sistema operativo podrá acceder a PostgreSQL como el usuario _"postgres"_ de la base de datos

Para implementar estas medidas tendremos que cambiar la configuración por defecto siguiendo estos pasos:

1.  Para convertir la cuenta postgres del sistema operativo en una cuenta sin clave definida ejecutar como root:

    <pre>passwd -d postgres
    </pre>

2.  Comprobar que no teneis ninguna definición en pg_hba.conf para usuarios normales usando sockets (local) en el tipo de conexión. Si teneis usuarios usando sockets, cambiar el tipo de conexión a host y usar 127.0.0.1/255.255.255.255 (localhost) como IP de acceso. Con psql tendreis que utilizar <tt>psql -h localhost -U usuario</tt> para acceder al sistema.
3.  Cambiar en el fichero de configuración <tt>postgresql.conf</tt> las siguientes lineas:  

    <pre>listen_addresses = 'localhost' 
    unix_socket_permissions = 0700
    </pre>

    Si las bases de datos van a ser accedidas desde otras maquinas externas, tendreis que definir tambien en <tt>listen_addresses</tt> la IP del servidor postgreSQL.

4.  Actualizar el fichero <tt>pg_ident.conf</tt> con la siguiente linea:  

    <pre>administrador         postgres          postgres
    </pre>

    Y comprobar que la única linea en <tt>pg_hba.conf</tt> con información sobre el usuario _"postgres"_ es la siguiente:

    <pre>local   all         postgres        ident   administrador
    </pre>

No olvidar ejecutar un restart de PostgreSQL para que los cambios se instalen.

Como podeis ver en el siguiente ejemplo, ni siendo administrador root en nuestro sistema operativo podremos acceder como usuario _"postgres"_ a nuestro sistema de bases de datos PostgreSQL. Primero tendremos que convertirnos en usuario postgres en nuestro sistema operativo.

<pre>[usuario@server:~] $ psql -U postgres
psql: could not connect to server: Permission denied
        Is the server running locally and accepting
        connections on Unix domain socket "/tmp/.s.PGSQL.5432"?

[usuario@server:~] $ psql -h localhost -U postgres
psql: FATAL:  no pg_hba.conf entry for host "127.0.0.1", user "postgres", database "postgres", SSL off

[root@server:~] # psql
psql: FATAL:  no pg_hba.conf entry for host "[local]", user "root", database "root", SSL off

[root@server:~] # psql -U postgres
psql: FATAL:  Ident authentication failed for user "postgres"

[root@server:~] # su - postgres
[postgres@server:~] $ psql

Welcome to psql 8.3.7, the PostgreSQL interactive terminal.

Type:  \copyright for distribution terms
       \h for help with SQL commands
       \? for help with psql commands
       \g or terminate with semicolon to execute query
       \q to quit

postgres=# 

</pre>

Y por último solo nos queda comentar que en sistemas que estén en producción y con datos importantes, debeis restringir a un mínimo el numero de personas con acceso a la cuenta _"postgres"_ del sistema. Solamente administradores de confianza y que sepan que es lo que están haciendo deberian de obtener este acceso para evitar problemas mayores.

</div>

</div>

<div id="node-single-comment">

<section rel="schema:comment">

## Añadir nuevo comentario

<form class="comment-comment-form comment-form" data-drupal-selector="comment-form" action="/es/comment/reply/node/63/comment" method="post" id="comment-form" accept-charset="UTF-8">

<div class="js-form-item form-item js-form-type-textfield form-item-name js-form-item-name"><label for="edit-name">Su nombre</label> <input data-drupal-default-value="Anónimo" data-drupal-selector="edit-name" id="edit-name" name="name" value="" size="30" maxlength="60" class="form-text" type="text"></div>

<input autocomplete="off" data-drupal-selector="form-aeurjigcztybslz3mbxps8a1nttr5yzvcwbcqetjlq0" name="form_build_id" value="form-AEuRjIgCzTybSlz3mBxPs8a1NTTR5yzvCWbcqetjlq0" type="hidden"> <input data-drupal-selector="edit-comment-comment-form" name="form_id" value="comment_comment_form" type="hidden">

<div class="field--type-language field--name-langcode field--widget-language-select js-form-wrapper form-wrapper" data-drupal-selector="edit-langcode-wrapper" id="edit-langcode-wrapper">

<div class="js-form-item form-item js-form-type-language-select form-item-langcode-0-value js-form-item-langcode-0-value"><label for="edit-langcode-0-value">Idioma</label> <select data-drupal-selector="edit-langcode-0-value" aria-describedby="edit-langcode-0-value--description" id="edit-langcode-0-value" name="langcode[0][value]" class="form-select"><option value="en">Inglés</option><option value="es" selected="selected">Español</option><option value="und">- Sin especificar -</option><option value="zxx">- No aplicable -</option></select>

<div id="edit-langcode-0-value--description" class="description">Código de idioma del comentario.</div>

</div>

</div>

<div class="field--type-string field--name-subject field--widget-string-textfield js-form-wrapper form-wrapper" data-drupal-selector="edit-subject-wrapper" id="edit-subject-wrapper">

<div class="js-form-item form-item js-form-type-textfield form-item-subject-0-value js-form-item-subject-0-value"><label for="edit-subject-0-value">Subject</label> <input class="js-text-full text-full form-text" data-drupal-selector="edit-subject-0-value" id="edit-subject-0-value" name="subject[0][value]" value="" size="60" maxlength="64" placeholder="" type="text"></div>

</div>

<div class="field--type-text-long field--name-comment-body field--widget-text-textarea js-form-wrapper form-wrapper" data-drupal-selector="edit-comment-body-wrapper" id="edit-comment-body-wrapper">

<div class="js-text-format-wrapper js-form-item form-item">

<div class="js-form-item form-item js-form-type-textarea form-item-comment-body-0-value js-form-item-comment-body-0-value"><label for="edit-comment-body-0-value" class="js-form-required form-required">Comentario</label>

<div><textarea class="js-text-full text-full form-textarea required" data-drupal-selector="edit-comment-body-0-value" id="edit-comment-body-0-value" name="comment_body[0][value]" rows="5" cols="60" placeholder="" required="required" aria-required="true"></textarea></div>

</div>

<div class="filter-wrapper js-form-wrapper form-wrapper" data-drupal-selector="edit-comment-body-0-format" id="edit-comment-body-0-format">

<div class="filter-help js-form-wrapper form-wrapper" data-drupal-selector="edit-comment-body-0-format-help" id="edit-comment-body-0-format-help">[Acerca de formatos de texto](/es/filter/tips)</div>

<div class="filter-guidelines js-form-wrapper form-wrapper" data-drupal-selector="edit-comment-body-0-format-guidelines" id="edit-comment-body-0-format-guidelines">

<div>

#### Texto sin formato

*   No se permiten etiquetas HTML.
*   Saltos automáticos de líneas y de párrafos.
*   Las direcciones de correos electrónicos y páginas web se convierten en enlaces automáticamente.

</div>

</div>

</div>

</div>

</div>

<div class="captcha"><input data-drupal-selector="edit-captcha-sid" name="captcha_sid" value="73020" type="hidden"> <input data-drupal-selector="edit-captcha-token" name="captcha_token" value="0198391e1ec70afe3d36251cf035bab7" type="hidden"> <input data-drupal-selector="edit-captcha-response" name="captcha_response" value="Google no captcha" type="hidden">

<div class="g-recaptcha" data-sitekey="6Ldn5yMUAAAAADNj_GWmrljBc8m6obmXW6rGT-5u" data-theme="light" data-type="image">

<div style="width: 304px; height: 78px;">

<div><iframe src="https://www.google.com/recaptcha/api2/anchor?ar=1&amp;k=6Ldn5yMUAAAAADNj_GWmrljBc8m6obmXW6rGT-5u&amp;co=aHR0cHM6Ly9lLW1jMi5uZXQ6NDQz&amp;hl=es&amp;type=image&amp;v=v1550471573786&amp;theme=light&amp;size=normal&amp;cb=vhyo2dpap0tw" role="presentation" name="a-vhpxq9cj7z4u" scrolling="no" sandbox="allow-forms allow-popups allow-same-origin allow-scripts allow-top-navigation allow-modals allow-popups-to-escape-sandbox" width="304" height="78" frameborder="0"></iframe></div>

<textarea id="g-recaptcha-response" name="g-recaptcha-response" class="g-recaptcha-response" style="width: 250px; height: 40px; border: 1px solid rgb(193, 193, 193); margin: 10px 25px; padding: 0px; resize: none; display: none;"></textarea></div>

</div>

<noscript>

<div style="width: 302px; height: 352px;">

<div style="width: 302px; height: 352px; position: relative;">

<div style="width: 302px; height: 352px; position: absolute;"><iframe src="https://www.google.com/recaptcha/api/fallback?k=6Ldn5yMUAAAAADNj_GWmrljBc8m6obmXW6rGT-5u&amp;hl=es" scrolling="no" style="width: 302px; height:352px; border-style: none;" frameborder="0"></iframe></div>

<div style="width: 250px; height: 80px; position: absolute; border-style: none; bottom: 21px; left: 25px; margin: 0px; padding: 0px; right: 25px;"><textarea id="g-recaptcha-response" name="g-recaptcha-response" class="g-recaptcha-response" style="width: 250px; height: 80px; border: 1px solid #c1c1c1; margin: 0px; padding: 0px; resize: none;" value=""></textarea></div>

</div>

</div>

</noscript>

</div>

<div data-drupal-selector="edit-actions" class="form-actions js-form-wrapper form-wrapper" id="edit-actions"><input data-drupal-selector="edit-submit" id="edit-submit" name="op" value="Guardar" class="button button--primary js-form-submit form-submit" type="submit"> <input data-drupal-selector="edit-preview" id="edit-preview" name="op" value="Previsualizar" class="button js-form-submit form-submit" type="submit"></div>

</form>

</section>

</div>

</div>

</div>

</article>

</div>