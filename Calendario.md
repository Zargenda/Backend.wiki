Aqui van a ir los enpoinds del calendario de la aplicacion para cualquier cambio o duda usar whatsapp, en esta caso el de Alejandro

# Creacion del calendario
**No os preocupeis de parsearlo vosotros como no sabia como me mandabais las fechas he puesto esto, si me pasais un ejemplo de como os lo saca el DataPicker lo hago yo al recibir la peticion.**
```
http://localhost:8080/IniciarC?Ini1=2021-09-11&Fin1=2022-02-11&Ini2=2022-02-12&Fin2=2022-06-11
```
Tardara un rato pues tiene que crear bastantes entradas en la DB elephat

Una vez termina os devolvera la base de datos en JSON:
```
...
 {
        "date": "2021-09-15",
        "type": "SCHOOL",
        "day": "Wed",
        "week": "a1",
        "comment": null
    },
    {
        "date": "2021-09-16",
        "type": "SCHOOL",
        "day": "Thu",
        "week": "a1",
        "comment": null
    },
    {
        "date": "2021-09-17",
        "type": "SCHOOL",
        "day": "Fri",
        "week": "a1",
        "comment": null
    },
    {
        "date": "2021-09-18",
        "type": "FESTIVE",
        "day": "Sat",
        "week": "",
        "comment": null
    },
    {
        "date": "2021-09-19",
        "type": "FESTIVE",
        "day": "Sun",
        "week": "",
        "comment": null
    },
    {
        "date": "2021-09-20",
        "type": "SCHOOL",
        "day": "Mon",
        "week": "b1",
        "comment": null
    },
    {
        "date": "2021-09-21",
        "type": "SCHOOL",
        "day": "Tue",
        "week": "b1",
        "comment": null
    },
    {
        "date": "2021-09-22",
        "type": "SCHOOL",
        "day": "Wed",
        "week": "b1",
        "comment": null
    },
    {
        "date": "2021-09-23",
        "type": "SCHOOL",
        "day": "Thu",
        "week": "b1",
        "comment": null
    },
    {
        "date": "2021-09-24",
        "type": "SCHOOL",
        "day": "Fri",
        "week": "b1",
        "comment": null
    },
    {
        "date": "2021-09-25",
        "type": "FESTIVE",
        "day": "Sat",
        "week": "",
        "comment": null
    },
...
```
