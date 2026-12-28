\# Hoja de comandos de terminal



| Comando | Qué hace |

|---|---|

| pwd | Muestra en qué carpeta estoy |

| ls -la | Lista todos los archivos con detalles |

| cd carpeta | Entra a una carpeta (cd .. sube, cd \~ va a mi carpeta personal) |

| mkdir nombre | Crea una carpeta |

| touch archivo | Crea un archivo vacío |

| echo "texto" > archivo | Escribe texto en un archivo (reemplaza) |

| echo "texto" >> archivo | Agrega texto al final del archivo |

| cat archivo | Muestra el contenido de un archivo |

| cp origen destino | Copia un archivo |

| mv origen destino | Mueve o renombra |

| rm -i archivo | Borra pidiendo confirmación (no hay papelera) |

| head -n 3 archivo | Muestra las primeras 3 líneas |

| tail -n 2 archivo | Muestra las últimas 2 líneas |

| tail -n +2 archivo | Muestra desde la línea 2 (quita el encabezado) |

| wc -l archivo | Cuenta las líneas |

| grep "texto" archivo | Muestra las líneas que contienen el texto |

| cut -d';' -f3 archivo | Toma la columna 3 (el separador va entre comillas) |

| sort -n | Ordena numéricamente |

| comando1 \\| comando2 | Pasa el resultado de uno al siguiente |



Regla: si un carácter especial (;  |  >) debe tratarse como texto, va entre comillas.

