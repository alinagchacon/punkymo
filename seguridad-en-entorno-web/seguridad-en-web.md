# Seguridad en web

Aunque el firewall perimetral de la esté bien configurado, desplegar un servidor web sin inspección en capa de aplicación (capa 7 de OSI) expone cualquier servicio a:&#x20;

* inyecciones SQL,&#x20;
* XSS&#x20;
* explotación de vulnerabilidades de día cero

Dominar las alternativas WAF (open source) y Cloud permite decidir cuándo delegar el filtrado en el perímetro en la nube y cuándo desplegar motores autoalojados modernos capaces de frenar ataques complejos sin degradar el rendimiento ni disparar los falsos positivos.<br>

### Soluciones WAF - open source - y Cloud

En una infraestructura web profesional existen dos grandes estrategias de protección:&#x20;

1. filtrar el tráfico antes de que alcance nuestra red mediante plataformas Cloud o&#x20;
2. integrar un WAF Open Source directamente sobre nuestros proxies inversos y servidores web.<br>

* Soluciones Cloud - Perímetro exterior:
  * **Cloudflare WAF**: Actúa como proxy inverso y CDN global, aplicando reglas administradas, escudos anti-DDoS, modo _Under-Attack_ e inteligencia colectiva antes de que el tráfico toque nuestra DMZ.
  * **AppTrana**: Plataforma WAAP gestionada en la nube que combina modelos de inteligencia artificial y _machine learning_ con validación de expertos humanos para operar en modo bloqueo desde el primer día sin falsos positivos.
* Alternativas WAF Open Source - Control a nivel de la Infraestructura:
  * **BunkerWeb**: Solución todo-en-uno basada en Docker que empaqueta NGINX, ModSecurity, certificados automáticos con Let's Encrypt, bloqueo de bots y una interfaz web lista para administrar sin editar ficheros complejos.
  * **Coraza WAF**: Sucesor moderno de [ModSecurity](https://modsecurity.org/) escrito en [Go](https://es.wikipedia.org/wiki/Go_\(lenguaje_de_programaci%C3%B3n\)). Ofrece mayor velocidad, ejecución nativa en entornos cloud-native ([Caddy](https://caddyserver.com/docs/quick-starts/reverse-proxy), [Traefik](https://traefik.io/traefik), Envoy, Kubernetes) y compatibilidad total con el conjunto de reglas [OWASP CRS](https://owasp.org/projects/crs).
  * **CrowdSec + AppSec**: Arquitectura colaborativa que une un motor de comportamiento (bloqueo mediante listas compartidas de IPs maliciosas en tiempo real) con un componente WAF para inspeccionar peticiones HTTP.
  * SafeLine WAF: WAF autoalojado basado en análisis semántico inteligente que interpreta la intención real del código recibido en las peticiones HTTP.
  * open-appsec: Motor WAF de código abierto impulsado por aprendizaje automático (_Machine Learning_) contextual que se adapta al tráfico legítimo de cada aplicación.

| **Solución WAF**      | **Modelo de Despliegue** | **Motor / Enfoque**           | **Escenario Ideal**                                         |
| --------------------- | ------------------------ | ----------------------------- | ----------------------------------------------------------- |
| Cloudflare / AppTrana | Cloud (SaaS / Proxy)     | Reglas globales + IA/ML       | Mitigación DDoS y protección perimetral externa             |
| BunkerWeb             | Open Source (Docker)     | NGINX + ModSecurity + UI      | Despliegue rápido todo-en-uno con gestión visual            |
| Coraza WAF            | Open Source (Go)         | OWASP CRS de alto rendimiento | Microservicios, Kubernetes, Caddy o Traefik                 |
| CrowdSec + AppSec     | Open Source (Agente)     | Inteligencia colectiva + WAF  | Defensa colaborativa frente a bots y escáneres              |
| SafeLine WAF          | Open Source (Proxy)      | Análisis semántico de tráfico | Frenar inyecciones ofuscadas con baja tasa de error         |
| open-appsec           | Open Source (Plugin)     | Machine Learning contextual   | <p>Protección autónoma frente a ataques de día cero<br></p> |

#### Reglas estáticas frente a Análisis semántico y Machine Learning

Durante años, ModSecurity combinado con OWASP Core Rule Set (CRS) ha sido el estándar de la industria mediante reglas estáticas basadas en expresiones regulares (_regex_). Sin embargo, las amenazas actuales exigen comprender las diferencias arquitectónicas entre los tres enfoques de detección:<br>

1. Reglas estáticas y Firmas (ModSecurity + OWASP CRS): Comparan cada petición HTTP contra miles de patrones predefinidos de ataques conocidos (como cadenas típicas de SQLi o etiquetas de XSS). Su punto débil es doble: requieren mantenimiento constante para reducir falsos positivos (bloquear usuarios legítimos que envían caracteres especiales) y pueden ser evadidas mediante técnicas de ofuscación o ataques zero-day cuya firma aún no existe.
2. Análisis Semántico (SafeLine WAF): En lugar de buscar cadenas de texto fijas mediante expresiones regulares, tokeniza y analiza la estructura léxica y sintáctica de los parámetros (como si fuera un compilador o intérprete de SQL/HTML). Si un atacante ofusca una consulta SQL usando comentarios anidados o codificaciones inusuales, el motor semántico detecta que la estructura resultante altera la lógica de la consulta y la bloquea sin necesitar una firma previa.
3. Modelos de Machine Learning Contextual (open-appsec / AppTrana): Analizan múltiples indicadores simultáneos de cada petición (longitud, estructura de parámetros, frecuencia, cabeceras y comportamiento histórico de los usuarios en esa ruta). Al aprender cómo funciona legítimamente la aplicación, detectan desviaciones anómalas propias de exploits inéditos de día cero sin depender de actualizaciones manuales de reglas.

### Ejemplos prácticos

Veamos estos conceptos en el terreno de la administración de sistemas para decidir cómo desplegar un WAF en contenedores y cómo responde cada motor ante un ataque de día cero.

#### Ejemplo 1

Elección e Integración de un WAF Open Source en una DMZ con ContenedoresDispones de una aplicación web desplegada sobre Docker en tu DMZ pública y necesitas protegerla sin depender de un servicio externo de pago.<br>

**1.Evaluar el stack y la carga operativa:**&#x53;i buscas rapidez de puesta en marcha con interfaz gráfica, TLS automático y bloqueo de bots integrado, elige BunkerWeb. Si ya utilizas Traefik o Caddy en un clúster moderno y priorizas latencia mínima en Go, selecciona Coraza WAF.<br>

**2.Configurar el flujo de tráfico inverso:**&#x53;itúa el WAF delante del servidor de aplicaciones (PHP, Node o Python) para que reciba todas las peticiones entrantes por TCP 443 y reenvíe únicamente el tráfico limpio por la red interna privada.<br>

**3.Activar políticas base en modo detección:**&#x48;abilita el conjunto de reglas OWASP CRS o las políticas predeterminadas en modo monitorización (DetectionOnly) durante 24-48 horas para identificar posibles falsos positivos en formularios o APIs propias.<br>

**4.Reforzar con inteligencia colectiva y pasar a bloqueo:**&#x49;ntegra CrowdSec para bloquear automáticamente IPs con reputación maliciosa confirmada por la comunidad y cambia la directiva del WAF a modo bloqueo activo (On).<br>

#### Ejemplo 2

Respuesta ante una Inyección SQL Ofuscada de Día CeroUn atacante envía un parámetro de búsqueda manipulado con codificación mixta y comentarios inline para intentar extraer datos de la base de datos mediante una variante no catalogada.<br>

**1.Evaluación mediante reglas estáticas (ModSecurity):**&#x45;l motor ejecuta expresiones regulares buscando palabras clave clásicas como UNION SELECT. Si la ofuscación rompe el patrón esperado por la regex, la petición puede pasar hacia el backend; si la regla es demasiado genérica, bloqueará búsquedas legítimas.<br>

**2.Evaluación mediante análisis semántico (SafeLine WAF):**&#x45;l analizador decodifica las capas de transporte, elimina comentarios inertes y construye el árbol sintáctico del parámetro. Al identificar una estructura de comando SQL válida donde solo debería existir un literal de texto, bloquea la petición al instante.<br>

**3.Evaluación mediante Machine Learning (open-appsec):**&#x45;l modelo compara la entropía, la estructura sintáctica y el patrón de uso del parámetro frente al perfil normal aprendido de ese endpoint. Al calcular una probabilidad crítica de anomalía de inyección, detiene el ataque zero-day sin haber visto nunca esa firma.<br>

