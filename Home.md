### Diego García Rueda - A01735217
# Reporte Actividad 5


# Introducción
En este reporte se muestra el proceso de realizacion de la Actividad 5, esta consiste en crear una animación en la placa Raspberry, en ella se animará un objeto que en un area de 800 x 600 pixeles se moverá a lo largo y ancho de la pantalla de juego. Este objeto tendra una dimensión de 70 x 75 pixeles. 

La animación consiste en el objeto anteriormenmte mencioinado se mueva a traves del area designada, al pasar el cursor sobre el area, este adaptará una forma difernte (una imgen cargada anteriormente), si el cursor toca el objeto en movimiento se ejecutara un sonido, en cambio si se hace click en el área y el objeto no se encuentra en esa ubicación entonces se reproducirá otro sonido.

Como dato adicional tenemos que detsacar que el area tendra un color de fondo seleccionado anteriormente, tendrá musica de fondo,todo esto será detallado a continuación en este reporte.

# Desarrollo
## Código
### Sonido de fondo

Para desarrollar todas las funciones amnteriormenrte mencionadas se tuvieron que usar diversas librerias como lo son: _pygame_, _eyed3_ y _mixer_. Lo primero que se realiza es el código para el sonido de fondo, para realizar esto se usará la libreria _mixer_, en este caso se importa la canción seleccionada indicando la ruta en la que se encuentra, usando la misma dirección se carga la información del rachivo, en este caso se busca que en la consola se impriman el titulo del sonido, el artista y el album, en caso de que el archivo usado no tenga esta información, no se imprimirá nada en la terminal. El código utilizado es el siguiente:

```py
pygame.mixer.init() #Starts the mixer
pygame.mixer.music.load("/home/drigor130/Descargas/Act5Mod4/Celeste.mp3")
pygame.mixer.music.play()
audiofile = eyed3.load("/home/drigor130/Descargas/Act5Mod4/Celeste.mp3")
title= str(audiofile.tag.title)
artist = str(audiofile.tag.artist)
album = str(audiofile.tag.album)
print(title)
print(artist)
print(album)
```
###  Imagen target y cursor
Para ambas imagenes las manipularemos usando clases usando como parametro en ambas: _pygame.sprite.Sprite_. El primero que se realiza será el cursor. Lo primero que se hace es inializar el Sprite, posteriormente usando la linea _load_image_ se selccioná el archivo que contiene la imagen en la que se transformará el cursor al encontrarse dentro del área.

Para determinar la posición de este objeto se utiliza la linea _pygame.mouse.get_pos()_, teniendo este valor automaticamente el objeto se posicionará donde se encuentre el mouse en ese momento. Finalmente se define si es que el cursor tuvo una colisión con otro objeto (que en este caso es el target), en caso de que si hay una colisión se realizarán funciones que afectaran tanto al cursor como al target. Estas seran explicadas posteriormente.

El codigo del cursor es el siguiente:
```py
class Fist(pygame.sprite.Sprite):
    """moves a clenched fist on the screen, following the mouse"""
    def __init__(self):
        pygame.sprite.Sprite.__init__(self) #call Sprite initializer
        self.image, self.rect = load_image('sword.png', -1)
        self.punching = 0

    def update(self):
        "move the fist based on the mouse position"
        pos = pygame.mouse.get_pos()
        self.rect.midtop = pos
        if self.punching:
            self.rect.move_ip(5, 10)

    def punch(self, target):
        "returns true if the fist collides with the target"
        if not self.punching:
            self.punching = 1
            hitbox = self.rect.inflate(-5, -5)
            return hitbox.colliderect(target.rect)

    def unpunch(self):
        "called to pull the fist back"
        self.punching = 0
```
En el caso del target se realiza el mismo proceso que con el cursor usando como parámetro un _Sprite_ de _pygame_, este sprite se inicializa y posteriomente se carga seleccionando la imagen que se requiera usar. Se establecen algunos atributos como lo son: 
* Tamaño del área de la superficie o área de la animación.
* Área de la imagen (target).
* Velocidad de movimiento vertical y horizontal, en este caso ambas tienen el mismo valor.
* _Dizzy_. Valor de rotación o mareado (este se usara en el caso de que hayan colisiones).
```py
  def __init__(self):
        pygame.sprite.Sprite.__init__(self) #call Sprite intializer
        self.image, self.rect = load_image('pacman.png', -1)
        screen = pygame.display.get_surface()
        self.area = screen.get_rect()
        self.rect.topleft = 10, 10
        self.move = 5
        self.moveY = self.move
        self.dizzy = 0
```
### Movimiento del Target
El primer método es el movimeinto del target, este depndera del atributo _Dizzy_ ya que dependiendo del valor que tenga este el target se seguirá moviendo con normalidad o empezará a girar (esto ocurre si es que hay alguna colisión). Para alguna de las 2 opciones se usan los siguioentes métodos: __spin_ y __walk_.
```py
    def update(self):
        "walk or spin, depending on the monkeys state"
        if self.dizzy:
            self._spin()
        else:
            self._walk()
```
### _walk
El primer caso es cuando no hay una colisión, aqui se define el movimiento del target, se define en que espacio puede moverse, por eso se delimita que esta area tiene que ser la misma are en la que se realiza la animación, para esto se usan los atributos _top, bottom, left_ y _right_ del área y del target.

En caso de que se intente salir el target por la parte superior o inferior de la pantalla se uinvierte el movimiento en el eje vertical para que "rebote" en ambos bordes. En el casod e que se intente salir por los laterales se realiza la mismaa acción solo que en este casoi invirtiendo el movimiento horizontal y además volteando la imagen horizontalmente para que tenga un mejor efecto este rebote.
```py
def _walk(self):
        "move the monkey across the screen, and turn at the ends"
        if (self.rect.bottom > self.area.bottom or self.rect.top < self.area.top):
            self.moveY = -self.moveY
        newpos = self.rect.move((self.move, self.moveY))
        if self.rect.left < self.area.left or \
            self.rect.right > self.area.right:
            self.move = -self.move
            newpos = self.rect.move((self.move, self.moveY))
            self.image = pygame.transform.flip(self.image, 1, 0)
        self.rect = newpos
```
### _spin
Este método ocurre cuando hay una colisión entre le cursor y el target, consiste en que el target comience a rotar, para esto se usa la linea _pygame.transform.rotate_, en total rotara 360 grados, cuando alcance este valor,  _Dizzy_ volverá a tener un valor de 0, volviendo asi a su estado original. 

Esta rotacion es inicializada por otro método llamado _punched_, este método se activa al momento de existir una colisión.
```py
 def _spin(self):
        "spin the monkey image"
        center = self.rect.center
        self.dizzy = self.dizzy + 30
        if self.dizzy >= 360:
            self.dizzy = 0
            self.image = self.original
        else:
            rotate = pygame.transform.rotate
            self.image = rotate(self.original, self.dizzy)
        self.rect = self.image.get_rect(center=center)

    def punched(self):
        "this will cause the monkey to start spinning"
        if not self.dizzy:
            self.dizzy = 1
            self.original = self.image```

###Función Main
