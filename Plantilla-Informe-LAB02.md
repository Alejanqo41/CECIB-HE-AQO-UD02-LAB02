# Plantilla del informe · Laboratorio UD02 (LAB02 · Footprinting de *Drupalia, S. L.*)

**Módulo 5025 · Curso de Especialización en Ciberseguridad**

> **Cómo usarla.** El documentalista la rellena **durante las dos sesiones**, a medida que el equipo
> avanza. Sustituid lo que va entre `[corchetes]`. La estructura sigue la del informe de
> footprinting que propone el libro (actividad 2.15): objetivo, información de dominio, web,
> archivos, buscadores, personas y filtraciones, y conclusiones. Un informe por equipo, entregado
> en Moodle.

```mermaid
flowchart LR
    A["2 · Alcance<br/>Sesión 01, al empezar"] --> B["3 · DNS<br/>Sesión 01"]
    B --> C["4 a 7 · Web, archivos,<br/>buscadores, personas<br/>Sesión 02"]
    C --> D["8 · Mapa de activos<br/>y 9 · Hallazgos"]
    D --> E["1 · Resumen<br/>al final"]
    style B fill:#cfe2ff,stroke:#0d6efd
    style C fill:#fff3cd,stroke:#ffc107
    style E fill:#d1e7dd,stroke:#198754
```

> **Regla de las evidencias.** Todo hallazgo lleva el comando que lo reproduce y lo importante de
> su salida. Lo que no se puede reproducir desde fuera (por ejemplo, algo leído en `~/lab-ud02`) no
> cuenta.

---

## 1. Resumen ejecutivo (rellenar al final)

*Cinco o seis frases para la dirección de *Drupalia*, sin tecnicismos: qué se ha analizado, qué
información sensible está al alcance de cualquiera, qué riesgo supone y las tres acciones más
urgentes.*

[ ]

> **Ejemplo de tono (no de contenido):** «Hemos comprobado qué puede averiguar sobre la empresa
> cualquier persona desde Internet, sin entrar en ningún sistema. Hemos obtenido el plano de su red
> interna, los nombres y correos de su personal y una contraseña de su base de datos. Con esta
> información, un atacante podría preparar un ataque muy dirigido. Recomendamos, en primer lugar,
> cambiar esa contraseña hoy mismo.»

---

## 2. Datos y alcance (rellenar al empezar la Sesión 01)

| Campo | Valor |
|---|---|
| Equipo | [ 4 ] |
| Roles Sesión 01 (Operador / Investigador / Documentalista) | [ Álvaro ] / [ Alejandro ] / [ Raúl ] |
| Roles Sesión 02 | [ ] / [ ] / [ ] |
| Fechas | [ 3/12/2026 ] y [ 9/12/2026 ] |
| Objetivo | Dominio `drupalia.lab`; servidores `172.30.2.53`, `172.30.2.54` y `172.30.2.80` |
| Permitido | Consultas DNS, AXFR, fuerza bruta e inversa en `172.30.2.0/24`; descarga y análisis del contenido web; recon-ng contra `drupalia.lab`; AXFR a `zonetransfer.me` |
| Prohibido | Otras IP o dominios, escaneo de puertos, uso de credenciales encontradas, denegación de servicio |
| ¿Despliegue correcto (cotejo D1–D4)? | [Sí / No] |

---

## 3. Información de dominio y DNS (Sesión 01)

> **Pregunta de ayuda para la IA:** «Esta es la salida de `dig` para los registros MX, TXT y SRV de
> un dominio [pego fragmento]. ¿Qué servicios y proveedores puedo deducir de ella?»

### 3.1. Anonimato (fase A)

| Comprobación | Resultado | Captura |
|---|---|---|
| IP pública sin Tor | [ 95.124.217.185 ] | [n.º1] |
| IP pública con Tor + proxychains | [ 150.40.102.57 ] | [n.º2] |

**¿Qué tráfico **no** queda protegido por `proxychains` y por qué?** [ Proxychains solo redirigue conexiones TCP, por lo que el tráfico UTP, como las consultas de DNS tradicionales realizadas con Dig, no quedan protegido. Esto puede provocar fugas DNS, revelando los dominios consultados aunque el resto del tráfico pase por tor.]

### 3.2. whois y registros públicos (fase B)

| Comando | Qué esperamos | Qué ha salido (lo importante) | Qué deducimos | Captura |
|---|---|---|---|---|
| [ whois zonetransfer.me ] | [ Obtener información pública sobre los registros del dominio: registrador, fechas, servidores DNS y datos del titular. ] | [ Registrador: Mesh Digital Limited. Creación: 27/12/2011. Actualización: 11/08/2026. Expiración: 27/12/2028. NameServers: nsztm1.digi.ninja y nsztm2.digi.ninja. DNSSEC: unsigned. Titular protegido mediante domains by proxi, LLC. ] | [ El dominio utiliza 2 servidores DNS y oculta los datos personales del titular mediante un servicio de privacidad. La información obtenida permite identificar los servidores que consultaremos posteriormente para comprobar si permiten transferencias de zona (AXFR). ] | [n.º3] |
| [ dig @172.30.2.53 drupalia.lab NS ] | [ Identificar los servidores DNS autoritativos del dominio drupalia.lab. ] | [ 2 registros NS: ns1.drupalia.lab(172.30.2.53) y ns2.drupalia.lab(172.30.2.54). Respuesta NOERROR y bandera AA (autoritativa) ] | [ El dominio dispone de 2 servidores DNS. El primero (ns1) y el segundo (ns2) serán los objetivos de las comprobaciones posteriores para analizar su configuración y seguridad. ] | [n.º4] |

> **Ejemplo de fila bien rellenada:**
>
> | Comando | Qué esperamos | Qué ha salido | Qué deducimos | Captura |
> |---|---|---|---|---|
> | `dig +short @172.30.2.53 drupalia.lab mx` | Los servidores de correo y su prioridad | `10 mail`, `20 mx-backup` | Dos servidores de correo propios; `mail` es el principal (menor prioridad = preferido) | 4 |

### 3.3. Transferencia de zona (fase C)

| Servidor | Comando | Resultado (¿transfiere? ¿cuántos registros?) | Captura |
|---|---|---|---|
| `zonetransfer.me` | [ dig @nsztm1.digi.ninja zonetrasfer.me AXFR ] | [ Si. Se han obtanido 53 registros DNS. ] | [n.º5] |
| `ns2` · `172.30.2.54` | [ dig @172.30.2.54 drupalia.lab AXFR ] | [ No. No se han obtenido registros. ] | [n.º6] |
| `ns1` · `172.30.2.53` | [ dig @172.30.2.53 drupalia.lab AXFR ] | [ Si. Se han obtenido 23 registros DNS. Se identifican servidores de correos, VPNs, VoIP, intranet y otros subdominios. ] | [n.º7] |
| Otras zonas pedidas | [ dig @172.30.2.53 corp.drupalia.lab AXFR ] | [ Si. Se han obtenido 9 registros. Se descubren infraestructura interna. ] | [n.º8] |

**¿Por qué un servidor transfiere y el otro no?** [ El servidor ns1 permite transferencias AXFR desde equipos no autorizados debido a una configuración incorrecta, mientras que ns2 la rechaza al tener restringido el acceso. Esto evidencia una configuración de seguridad inconsistente entre ambos servidores DNS. ]

### 3.4. Sin transferencia: fuerza bruta e inversa contra `ns2` (fase D)

| Técnica | Comando | N.º de nombres | Nombres que **solo** encontró esta técnica |
|---|---|---|---|
| Fuerza bruta (diccionario de [20] palabras) | [ dnsrecon -d drupalia.lab -n 172.30.2.54 -D ~/drupalia-diccionario.txt -t brt ] | [ 8 ] | [ dev.drupalia.lab e intranet.drupalia.lab ] |
| Resolución inversa (`172.30.2.0/24`) | [ dnsrecon -d drupalia.lab -r 172.30.2.0/24 -n 172.30.2.54 -t rvl ] | [ 8 ] | [ legacy-crm.drupalia.lab ] |
| Transferencia (referencia) | — | [ 23 ] | [ mx-backup.drupalia.lab, autodiscover.drupalia.lab y zz-nota-sysadmin.drupalia.lab ] |

**Conclusión de la comparación:** [ Las técnicas son complementarias: la fuerza bruta descubre nombres habituales, la resolución inversa puede revelar sistemas olvidados y AXFR ofrece una visión más completa de la zona DNS. ]

### 3.5. El rastro que hemos dejado (fase E)

| Técnica | ¿Deja huella en los servidores del cliente? | Línea de log que lo demuestra (si la hay) | Nivel (pasivo / semipasivo / activo) |
|---|---|---|---|
| whois | [ No en los servidores DNS de drupalia. La consulta se realiza al servicio whois del registrador. ] | [ No hay registros en los servidores DNS del cliente. ] | [ Pasivo ] |
| AXFR a `ns1` | [ Si. El servidor registra la transferencia de zonas. ] | [ AXFR started y AXFR ended: 23 records para drupalia.lab ] | [ Activo ] |
| AXFR rechazada en `ns2` | [ Si. El servidor registra el intento de transferencia y su rechazo. ] | [ zone transfer 'drupalia.lab/AXFR/IN' denied ] | [ Activo ] |
| Fuerza bruta | [ Las consultas llegan al servidor DNS, pero no aparecen individualmente en los logs consultados. ] | [ No se han encontrado registros de la consulta de fuerza bruta. ] | [ Activo ] |

---

## 4. Información de la web (Sesión 02, fase F)

> **Pregunta de ayuda para la IA:** «¿Qué es la cabecera `Host` de HTTP y cómo la usa un servidor
> con varios sitios virtuales?»

| Comando o acción | Qué esperamos | Qué ha salido (lo importante) | Captura |
|---|---|---|---|
| [descarga del sitio: curl -s http://172.30.2.80 -o web.html] | [ Descargar html de la página principal del servidor web. ] | [ Descarga correcta. Archivo web.html de 801 bytes. ] | [n.º9] |
| [búsqueda de comentarios y metadatos HTML: grep -inE '<!--\|<meta\|generator' web.html ] | [ Localizar comentarios HTML y metadatos que puedan revelar información tecnológica o interna. ] | [ Se identifica Drupal 7.57 en la línea 5. Los comentarios de la línea 9 y 10 revelan un subdominio dev.drupalia.lab y la existencia de un panel antigüo en /privado/. ] | [n.º10] |
| [`robots.txt` y cada ruta listada, con su código HTTP: curl -i http://172.30.2.80/robots.txt y comprobación de rutas mediante curl -o /dev/null -s -w "%{http_code}" ] | [ Identificar rutas excluidas del rastreo y comprobar su disponibilidad mediante códigos http ] | [ robots.txt devuelve HTTP 200 y contiene /privado/, /copias/ y /admin/. Resultados: /privado/ -> 200, /copias/ -> 403 y /admin/ -> 404 ] | [n.º11] |
| [comprobación de sitios virtuales descubiertos en el DNS mediante curl -i -H "host: dominio" http://172.30.2.80/ ] | [ Identificar los sitios virtuales asociados a los nombres descubiertos mediante DNS y comprobar su contenido. ] | [ www.drupalia.lab y dev.drupalia.lab responden con el HTTP 200. El primero muestra la web corporativa con drupal 7.57 y el segundo un entorno de desarrollo interno con versión candidata 3.2.0-rc1. Ambos comparten la ip 172.30.2.80. ] | [n.º12] |

**Tecnología y versión identificadas:** [ Drupal 7.57 y Nginx 1.31.10 ] · **¿Dónde?** [ Drupal 7.57 aparece en la etiqueta HTML (<"meta name="generator">) de la página principal. Nginx 1.31.10 aparece en la cabecera HTTP Server de las respuestas del servidor. ]
**¿Por qué `robots.txt` no protege nada?** [ Porque es un archivo público que indica a los buscadores que rutas deberían evitar, pero no bloquea el acceso a ellas. Cualquier usuario puede consultar sus contenidos e intentar acceder directamente a las rutas. Para protegerlas se necesitan mecanismos de autenticación y control de acceso. ]

---

## 5. Archivos y metadatos (Sesión 02, fase G)

| Fichero | Tipo real (`file`) | Metadatos relevantes | ¿Qué revela sobre la empresa? | Captura |
|---|---|---|---|---|
| `memoria-anual-2025.pdf` | [ PDF 1.4, una página ] | [ Autor: jmorales. Creador y productor: Microsoft Word 2013. Asunto: Uso interno. Fecha de creación: 15/01/2026. ] | [ Identifica al autor, el software utilizado y el caracter interno del documento. ] | [n.º13] |
| `procedimiento-teletrabajo.docx` | [ Microsoft Word 2007 + (DOCX) ] | [ Autor: lortega. Último modificador: admin.sistemas. Creación: 02/09/2025. Modificación: 20/11/2025. Empresa: Drupalia S.L. Plantilla: \\fileserv.corp.drupalia.lab\plantillas\normal.dotm. ] | [ Revela cuentas internas, software utilizado y una ruta de red que identificael servidor de archivos de la empresa. ] | [n.º14] |
| `foto-oficina.jpg` | [ Imagen .jpeg, 160x90 pixeles ] | [ Camara Canon EOS 2000D: software Adobe Photoshop liferoom 6.0; Autora Lucia hortega; Fecha: 14/10/2025; Coordenadas GPS: 37º 23' 21.60ºN, 5º59' 13,20" O. ] | [ Identifica el autor, el dispositivo utilizado y la ubicación geográfica asociada a la fotografía. ] | [n.º15] |

**¿Algún metadato confirma un activo que ya teníais del DNS? ¿Cuál?** [ Si. El metadato template del documento procedicimiento-teletrabajo.docx revela la ruta de red: \\fileserv.corp.drupalia.lab\plantillas\normal.dotm. Esto confirma la existencia del servidor fileserv.corp.drupalia.lab, que ya habiamos descubierto mediante la transferencia de zona DNS de corp.drupalia.lab, asociado a la IP: 10.20.0.20 ]

---

## 6. Buscadores y Shodan (Sesión 02, diseño de consultas)

*El dominio es ficticio y no está indexado: diseñad las consultas que **habrían** encontrado lo que
habéis visto si `drupalia.lab` fuera real.*

| # | Consulta (Google o Shodan) | Qué buscaría | ¿Qué hallazgo vuestro habría encontrado? |
|---|---|---|---|
| 1 | [ Google: site:drupalia.lab ] | [ Páginas indexadas perteneciente al dominio. ] | [ La web corporativa y posibles subdominios o páginas públicas. ] |
| 2 | [ Google: site:drupalia.lab (inurl:privado OR inurl:copias OR inurl:admin) ] | [ Directorios y rutas potencialmente sensibles. ] | [ Las rutas /privado/, /copias/ y /admin/ descubiertas en robots.txt ] |
| 3 | [ Google: site:drupalia.lab filetype:pdf OR filetype:docx ] | [ Documentos PDF y Word publicados ] | [ La memoria anual de 2025 y el procedimiento de teletrabajo. ] |
| 4 | [ Google: "dev.drupalia.lab" ] | [ Referencias públicas al entorno de desarrollo. ] | [ El subdominio dev.drupalia.lab y la información de su entorno interno. ] |
| 5 | [ Google: "fileserv.corp.drupalia.lab" ] | [ Referencias a servidores y recursos internos expuestos accidentalmente. ] | [ El servidor de archivos identificados mediante los metadatos del documento docx y la transferencia DNS. ] |
| S1 | [Shodan: hostname:drupalia.lab] | [ Sistemas y servicios accesibles asociados al dominio. ] | [ Los servidores de drupalia y los servicios que estuvieran expuestos publicamente. ] |
| S2 | [Shodan: hostname:dev.drupalia.lab port:80] | [ Servidor web del entorno de desarrollo accesible del internet. ] | [ Un sitio virtual de desarrollo que mostraba información interna y la versión candidata del proyecto. ] |

---

## 7. Personas y filtraciones (Sesión 02, fase H)

### 7.1. Personas e identidades

| Persona | Cargo | Correo (visto o deducido) | Usuario interno | Fuente |
|---|---|---|---|---|
| [ Juan Morales Diaz ] | [ Director técnico ] | [ jmorales@drupalia.lab ] | [ jmorales ] | [ Página equipo.html, comentario HTML y metadatos del PDF. ] |
| [ Lucia Ortega Ruiz ] | [ Responsable de Sistemas ] | [ lortega@drupalia.lab ] | [ lortega ] | [ Página equipo.html, metadatos del docx y fotografias. ] |
| [ Andrés Vidal Peña ] | [ Desarrollador Web ] | [ avidal@drupalia.lab ] | [ avidal ] | [ Página equipo.html. ] |
| [ Carmen Saez Lora ] | [ Administración y RR.HH ] | [ csaez@drupalia.lab ] | [ csaez ] | [ Página equipo.html. ] |

**Patrón de correo deducido:** [ Inicial del nombre + apellido@drupalia.lab ] · **¿En qué os basáis?** [ Las direcciones publicadas en equipo.html siguen el mismo formato: primera letra del nombre seguida del apellido. Por ejemplo, Juan Morales utiliza jmorales@drupalia.lab y Lucia Ortega utiliza lortega@drupalia.lab. Este patrón permite deducir posibles direcciones de correo de otros empleados si conocemos sus nombres. ]

### 7.2. Filtraciones

| Qué se ha filtrado | Dónde | Cómo lo habéis recuperado (comando) | Captura |
|---|---|---|---|
| [ Credenciales de acceso a la base de datos (servidor, usuario y contraseña y una API Key) ] | [ Repositorio Git expuesto públicamente en /.git/ , archivo config.php, primer commit 71834f3 ] | [ Con git-dumper http://172.30.2.80/.git/drupalia-repo y git show 71834f3:config.php ] | [n.º16.1] |

> Las credenciales se documentan **enmascaradas** en el resumen (por ejemplo, `Dr0p********`) y
> completas solo en la evidencia técnica. **No se prueban.**

**¿Por qué el *commit* que «quitó» el secreto no lo eliminó?** [ Porque Git conserva todas las versiones anteriores en su historial. El commit que eliminó las
credenciales solo modificó el archivo actual, pero no borró los datos del primer commit. Por
eso, cualquier persona con acceso al repositorio puede recuperar los secretos consultando
versiones anteriores. ]

### 7.3. Automatización con recon-ng (fase I)

| Paso | Comando | Resultado |
|---|---|---|
| [ 1. Instalación del módulo ] | [ marketplace install recon/domains-hosts/brute_hosts ] | [ Módulo DNS Hostname Brute Forcer instalado correctamente. ] |
| [ 2. Carga del módulo ] | [ modules load recon/domains-hosts/brute_hosts ] | [Módulo cargado en recon-ng. ] |
| [ 3. Configuracióndel objetivo ] | [ options set SOURCE drupalia.lab ] | [ Dominio objetivo configurado correctamente. ] |
| [ 4. Ejecución ] | [ run ] | [ Se probaron los nombres del diccionario mediante consultas DNS. No se encontraron hosts adicionales. ] |


**¿Qué aportó recon-ng frente al trabajo manual? ¿Qué no encontró?** [ Recon-ng permitió automatizar la búsqueda de subdominios mediante un diccionario de
nombres, realizando numerosas consultas DNS de forma sistemática y mostrando los
resultados en una misma ejecución. Frente al trabajo manual, facilitó la comprobación de
múltiples posibles nombres de host y redujo el tiempo necesario para realizar las consultas. Sin embargo, no encontró nuevos subdominios de drupalia.lab. Tampoco permitió
descubrir información que no estuviera contemplada en su diccionario, como posibles
nombres personalizados o servicios identificables mediante otras técnicas ]

---

## 8. Mapa de activos consolidado

Unid todo lo descubierto en las dos sesiones.

| Activo (nombre / ruta / persona) | IP o ubicación | Pública o interna | Qué es | Fuente(s) | Interés para un atacante |
|---|---|---|---|---|---|
| [ ns1.drupalia.lab ] | [172.30.2.53] | [ Interna ] | [ Servidor DNS principal. ] |[ Consultas DNS y AXFR. ] | [Alto] |
| [ ns2.drupalia.lab ] | [172.30.2.54] | [ Interna ] | [ Servidor DNS secundario. ] | [ Consultas DNS y prueba AXFR. ] | [Medio] |
| [ drupalia.lab ] | [172.30.2.80] | [ Interna ] | [ Servidor web que aloja el portal Drupal. ] | [ DNS, Nmap y reconocimiento HTTP. ] | [Alto] |
| [ vpn.drupalia.lab ] | [No determinada] | [ Interna ] | [ Servicio de acceso remoto VPN ] | [ Transferecia de zona DNS ] | [Alto] |
| [ dc01.corp.drupalia.lab ] | [No determinada] | [ Interna ] | [ Controlador de dominio corporativo ] | [ Transferencia de zona DNS ] | [Alto] |
| [ fileserv.corp.drupalia.lab ] | [10.20.0.20] | [ Interna ] | [ Servidor de archivos corporativo. ] | [ AXFR y metadatos de documentos. ] | [Alto] |
| [ erp.drupalia-lab ] | [10.20.0.30] | [ Interna ] | [ Sistema de planificación y gestión empresarial. ] | [ Transferencia de zona DNS. ] | [Alto] |
| [ directorio / dc01 ] | [10.20.0.10] | [ Interna ] | [ Servidor relacionaado con el directorio corporativo. ] | [ Transferencia de zona DNS. ] | [Alto] |
| [ intranet.drupalia.lab ] | [No determinada] | [ Interna ] | [ Portal interno de la organización. ] | [ Transferencia de zona DNS ] | [Alto] |
| [ copias.drupalia.lab ] | [No determinada] | [ Interna ] | [ Sistema relacionada con las copias de seguridad. ] | [ Transferencia de zona DNS. ] | [Alto] |
| [ legacy-crm.drupalia.lab ] | [172.30.2.77] | [ Interna ] | [ Antiguo sistema de gestión de clientes. ] | [ Resolución DNS inversa. ] | [Alto] |
| [ mail.drupalia.lab ] | [No determinada] | [ Interna ] | [ Servidor principal de correo. ] | [ Registros DNS MX. ] | [Alto] |
| [ mx-backup.drupalia.lab ] | [No determinada] | [ Interna ] | [ Servidor secundario de correo. ] | [ Registros DNS MX. ] | [Medio] |
| [ voip.drupalia.lab ] | [No determinada] | [ Interna ] | [ Servicio de telefonía IP. ] | [ Registros DNS SRV. ] | [Alto] |
| [ dev.drupalia.lab ] | [172.30.2.80] | [ Interna ] | [ Virtual host de desarrollo del portal. ] | [ Enumeración de hosts virtuales HTTP. ] | [Alto] |
| [ /privado/ ] | [172.30.2.80] | [ Interna ] | [ Ruta web que revela una zona privada. ] | [ Reconocimiento web y robots.txt. ] | [Alto] |
| [ /docs/ ] | [ 172.30.2.80 ] | [ Interna ] | [ Directorio web con documentos accesibles ] | [ Enumeración de directorios HTTP ] | [Alto] |
| [ memoria-anual-2025.pdf ] | [ /docs/ ] | [ Interna ] | [ Documento PDF con metadatos del autor. ] | [ Análisis de metadatos ] | [Medio] |
| [ procedimiento-teletrabajo.docx ] | [ /docs/ ] | [ Interna ] | [ Documento con metadatos de autora, modificador y referencias internas. ] | [ Análisis de metadatos ] | [Alto] |
| [ foto-oficina.jpg ] | [ /docs/ ] | [ Interna ] | [ Imagen publicada en el directorio de documentos. ] | [ Enumeración web. ] | [Medio] |
| [ equipo.html ] | [172.30.2.80] | [ Interna ] | [ Página con información de empleados y contactos. ] | [ Análisis del contenido web. ] | [Alto] |
| [ Juan Morales ] | [ equipo.html ] | [ Interna ] | [ Empleado identificado en la página del equipo. ] | [ OSINT y metadatos del PDF. ] | [Medio] |
| [ Lucía Ortega ] | [ equipo.html ] | [ Interna ] | [ Empleada identificada en la página y relacionada con los metadatos del DOCX. ] | [ OSINT y metadatos ] | [Medio] |
| [ Andrés Vidal ] | [ equipo.,html ] | [ Interna ] | [ Empleado identificado en la página del equipo. ] | [ Análisis de equipo.html. ] | [Medio] |
| [ Carmen Sáez ] | [ equipo.html ] | [ Interna ] | [ Empleada identificada en la página del equipo. ] | [ Análisis de equipo.html ] | [Medio] |
| [ /.git/ ] | [172.30.2.80] | [ Interna ] | [ Repositorio Git expuesto que permite recuperar el historial del código. ] | [ Reconocimiento web y git.dumper. ] | [Alto] |
| [ config.php ] | [ Repositorio Git ] | [ Interna ] | [ Archivo de configuración que contenía credenciales y una API Key en un commit anterior. ] | [ Historial Git y git diff. ] | [Alto] |
| [ Credenciales de base de datos ] | [ config.php, commit 71834f3 ] | [ Interna ] | [ Usuario,contraseña y dirección del servidor de base de datos expuestos en el historial. ] | [ Git show y Git diff. ] | [Alto] |
| [ API Key ] | [ config.php, commit 71834f3 ] | [ Interna ] | [ Clave de API expuesta en un commit anterior. ] |  [ Historial Git ] | [Alto] |

**Cadena de pistas** (cómo un hallazgo os llevó al siguiente):

```mermaid
flowchart LR
    A["[hallazgo]"] --> B["[hallazgo]"] --> C["[hallazgo]"] --> D["[hallazgo]"]
```

---

## 9. Hallazgos y recomendaciones

Un hallazgo es **un fallo del cliente**, no lo que habéis hecho vosotros. Una fila por fallo,
ordenadas de mayor a menor gravedad.

| # | Fallo encontrado | Por qué existe (causa) | Gravedad | Cómo corregirlo | Cómo comprobar que está corregido |
|---|---|---|---|---|---|
| 1 | [ Exposición de credenciales de bae de datos y una API Key en el historial del repositorio Git. ] | [ Se eliminaron los secretos del código actual, poero no se eliminaron de los commits anteriores. ] | [Alta] | [ Revocar y renovar las credenciales y la API Key. Eliminar los secretos del historial GIT y utilizar variables de entorno o un gestor de secretos. ] | [ Descargar de nuevo el repositorio y revisar todo su historial con git log y git grep para verificar que no aparecen secretos. ] |
| 2 | [ Transferencia de zona DNS (AXFR) permitida desde el servidor DNS principal. ] | [ El servidor DNS no restringe las transferencias de zona a servidores secundarios autorizados. ] | [ Alta ] | [ Configurar el servidor DNS para permitir AXFR únicamente a servidores secundarios autorizados y bloquear las solicitudes del resto. ] | [ Repetir la prueba AXFR desde un equipo no autorizado y comprobar que el servidor rechaza la solicitud . ] |
| 3 | [ Repositorio Git accesible desde el servidor web mediante la ruta /.git/. ] | [ El directorio interno del repositorio no está protegido ni excluido de la publicación web. ] | [ Alta ] | [ Bloquear el acceso HTTP al directorio .git mediante la configuración del servidor web y evitar publicar archivos internos. ] | [ Ejecutar curl -I http://172.30.2.80/.git/ y comprobar que devuelve un código de acceso denegado o que el recurso no está disponible. ] |
| 4 | [ Exposición de documentos internos y metadatos mediante el directorio /docs/. ] | [ Los documentos se encuentran en una ubicación accesible desde el servidor web sin controles de acceso adecuados. ] | [ Media ] | [ Trasladar los documentos sensibles fueraa del directorio público, eestablecer controles de acceso y eliminar metadatos innecesarios antes de publicar archivos. ] | [ Intentar acceder a los documentos desde un equipo sin autorización y comprobar que el servidor deniega el acceso. ] |


> **Ejemplo:**
>
> | # | Fallo | Causa | Gravedad | Cómo corregirlo | Cómo comprobarlo |
> |---|---|---|---|---|---|
> | 3 | El servidor web publica comentarios HTML con nombres de sitios internos y rutas | No se revisa el código antes de pasar a producción | Media | Eliminar comentarios en el proceso de publicación; revisar las plantillas | `curl -s http://www.drupalia.lab \| grep "<!--"` no devuelve nada |
>
> ❌ Evitad «Mejorar la seguridad del DNS» o «Hemos encontrado una flag».

---

## 10. Conclusiones

*¿Qué riesgo global supone la información expuesta? ¿Qué podría hacer un atacante con ella en las
siguientes fases (enumeración, ingeniería social, explotación)? ¿Qué os ha sorprendido?*

[ La información recopilada durante las dos sesiones demuestra que varios errores de configuración y exposición de datos pueden comprometer la seguridad de una organizacion. Aunque no hemos realizado una explotación de los sistemas, los hallazgos proporcionan a un atacacnte información valiosa para preparar ataques posteriores. 

La exposición de las zonas DNS permitió identificar servidores, subdominios y servicios internos. Por otro lado, los documentos publicados revelaron metadatos de empleados y referencias a la infraestructura corporativa, que podrían utilizarse para preparar ataques de ingeniería social y campañas de phishing personalizadas.

Uno de los hallazgos más importantes fue el repositorio Git expuesto, cuyo historial conservaba credenciales de base de datos y una API Key que habían sido eliminadas del código actual. Si siguieran siendo válidas, podrían facilita accesos no autorizados.

Lo que más nos ha sorprendido es la cantidad de información que puede obtenerse a partirde elementos aparentemente secundarios, como los metadatos de documentos o lasversiones antiguas de un repositorio.

En conclusión, la práctica demuestra que proteger una organización no consiste únicamente en asegurar sus sistemas, sino también en controlar la información que se publica configurar correctamente los servicios y evitar filtraciones que puedan servir como punto de partida para ataques más complejos.]

---

## 11. Uso de la IA

Cada integrante añade al menos una fila.

| Quién | Qué preguntamos | Qué aprendimos | ¿La IA se equivocó? ¿Cómo lo comprobamos? |
|---|---|---|---|
| [ Alejandro ] | [ Cómo realizar una transferencia de zona DNS mediante AXFR y analizar sus resultados. ] | [ Aprendimos a identificar servidores DNS y obtener información sobre la infraestructura mediante consultas DNS. ] | [ Comprobamos los resultados ejecutando los comandos en Kali y contrastando las respuestas DNS. ] |
| [ Álvaro ] | [ Cómo recuperar y analizar un repositorio Git expuesto en un servidor web. ] | [ Aprendimos que Git conserva el historial de versiones y que pueden recuperarse credenciales eliminadas del código actual. ] | [ Utilizamos git-dumper, git log y git diff para verificar los hallazgos. ] |
| [ Raúl ] | [ Cómo utilizar Recon-ng para automatizar la búsqueda de subdominios. ] | [ Aprendimos a instalar, configurar y ejecutar módulos de reconocimiento DNS. ] | [ Comprobamos la configuración con info y revisamos directamente la salida del módulo. ] |

**¿Qué datos del cliente **no** pegasteis en la IA y por qué?** [ No compartimos contraseñas completas, claves de API ni información sensible que pudiera permitir acceder a los sistemas del cliente. Aunque aparecieron durante el análisis, evitamos reproducirlas para proteger la confidencialidad y reducir el riesgo de exposición de credenciales. ]