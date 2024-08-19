Desde el shell de django podemos acceder a
la base de datos y configurar la información
almacenada.

python manage.py shell
<nombre_clase>.objects.all()

En el archivo models.py

class usuarioExtendido(models.Model):
codigo = models.CharField(max_lenght=128,default=’’)
telefono = models.CharField(max_lenght=128,default=’’)
ocupacion = models.CharField(max_lenght=128,default=’’)


Querys desde python
Para poder obtener información de la base de datos se
trabaja con los siguientes querys:

● <class-name>.objects.create()
● <class-name>.objects.all()
● <class-name>.objects.get(id=4)
● <class-name>.objects.filter(name=’alexander’).first()
● <class-name>.objects.filter(fecha__range = [‘f_i’,’f_f’])
● <class-name>.save()

