### Cartões CRC

|Classe|Embarcador|
| --- | --- |
|**Responsabilidades**|**Colaborações**|
|produto|Município|
|quantidade|Estado|
||País|

|Classe|Modal|
| --- | --- |
|**Subclasses:**|**Rodoviário, Aquaviário/Aéreo**|
|**Responsabilidades**|**Colaborações**|
|preço unitário||
|capacidade||
|velocidade||

|Classe|Modal Rodoviário|
| --- | --- |
|**Superclasse:**|Modal|
|**Responsabilidades**|**Colaborações**|
|preço unitário||
|capacidade||
|velocidade||
|pedágio||
|tem pedágio||

|Classe|Modal Aquaviário/Aéreo|
| --- | --- |
|**Superclasse:**|Modal|
|**Responsabilidades**|**Colaborações**|
|preço unitário||
|capacidade||
|velocidade||
|taxa do terminal||

|Classe|Operador de Transporte|
| --- | --- |
|**Responsabilidades**|**Colaborações**|
|quantidade a transportar|Localidade|
|rota|Embarcador|
|preço unitário||
|preço total||
|||

|Classe|Rota|
| --- | --- |
|**Responsabilidades**|**Colaborações**|
|origem|Municipio|
|destino|Modal|
|distância||
|tempo de percurso||
|caminho||

|Classe|Localidade|
| --- | --- |
|**Responsabilidades**|**Colaborações**|
|municipio||
|estado||
|pais||
|tem acordo comercial||