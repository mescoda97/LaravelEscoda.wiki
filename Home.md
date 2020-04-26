Welcome to the LaravelEscoda wiki!


Tenim les següents crides:

* /vivendes
* /vivendes/show
* /vivendes/show/edit


# vivendes

Al ser una crida GET, els paràmetres han d'anar a la URL. Si fos POST, anirien afegits en el cos de la request:

| Request |
| ------------- |
| GET /vivendes/show/{id} |

| Param | Values | Description |
| ------------- | ------------- | ------------- |
| id  | integer  | ID del barri del que volem saber les seves dades |


Aquesta response retorna les dades en format JSON, però podria tenir altres formats (XML, plain text):

| Response : JSON |
| ------------- |
| GET /vivendes/show/{id} |

| Param | Values | Description |
| ------------- | ------------- | ------------- |
| status | "OK" / "ERROR"  | Estat intern de la consulta/acció |
| vivendes  | integer  | Llistat de vivendes amb la seva informació corresponent |
| id  | integer  | ID del barri del que volem saber les seves dades |
