### Diego García Rueda - A01735217
# Reporte Actividad 5


# Introducción
En este reporte se muestra el proceso de realización de la Actividad 5, esta consiste en crear una animación en la placa Raspberry, en ella se animará un objeto que en un área de 800 x 600 pixeles se moverá a lo largo y ancho de la pantalla de juego. Este objeto tendrá una dimensión de 70 x 75 pixeles. 

La animación consiste en el objeto anteriormente mencionado se mueva a través del área designada, al pasar el cursor sobre el área, este adaptará una forma diferente (una imagen cargada anteriormente), si el cursor toca el objeto en movimiento se ejecutara un sonido, en cambio si se hace clic en el área y el objeto no se encuentra en esa ubicación entonces se reproducirá otro sonido.

Como dato adicional tenemos que destacar que el área tendrá un color de fondo seleccionado anteriormente, tendrá música de fondo,todo esto será detallado a continuación en este reporte.

# Desarrollo
## Código
### Sonido de fondo

Para desarrollar todas las funciones anteriormente mencionadas se tuvieron que usar diversas librerías como lo son: _pygame_, _eyed3_ y _mixer_. Lo primero que se realiza es el código para el sonido de fondo, para realizar esto se usará la librería _mixer_, en este caso se importa la canción seleccionada indicando la ruta en la que se encuentra, usando la misma dirección se carga la información del archivo, en este caso se busca que en la consola se impriman el titulo del sonido, el artista y el álbum, en caso de que el archivo usado no tenga esta información, no se imprimirá nada en la terminal. El código utilizado es el siguiente:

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
Para ambas imágenes las manipularemos usando clases usando como parámetro en ambas: _pygame.sprite.Sprite_. El primero que se realiza será el cursor. Lo primero que se hace es inicializar el Sprite, posteriormente usando la linea _load_image_ se selecciono el archivo que contiene la imagen en la que se transformará el cursor al encontrarse dentro del área.

Para determinar la posición de este objeto se utiliza la linea _pygame.mouse.get_pos()_, teniendo este valor automáticamente el objeto se posicionará donde se encuentre el mouse en ese momento. Finalmente se define si es que el cursor tuvo una colisión con otro objeto (que en este caso es el target), en caso de que si hay una colisión se realizarán funciones que afectaran tanto al cursor como al target. Estas serán explicadas posteriormente.

El código del cursor es el siguiente:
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
En el caso del target se realiza el mismo proceso que con el cursor usando como parámetro un _Sprite_ de _pygame_, este sprite se inicializa y posteriormente se carga seleccionando la imagen que se requiera usar. Se establecen algunos atributos como lo son: 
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
El primer método es el movimiento del target, este dependerá del atributo _Dizzy_ ya que dependiendo del valor que tenga este el target se seguirá moviendo con normalidad o empezará a girar (esto ocurre si es que hay alguna colisión). Para alguna de las 2 opciones se usan los siguientes métodos: __spin_ y __walk_.
```py
    def update(self):
        "walk or spin, depending on the monkeys state"
        if self.dizzy:
            self._spin()
        else:
            self._walk()
```
### _walk
El primer caso es cuando no hay una colisión, aquí se define el movimiento del target, se define en que espacio puede moverse, por eso se delimita que esta área tiene que ser la misma are en la que se realiza la animación, para esto se usan los atributos _top, bottom, left_ y _right_ del área y del target.

En caso de que se intente salir el target por la parte superior o inferior de la pantalla se invierte el movimiento en el eje vertical para que "rebote" en ambos bordes. En el caso e que se intente salir por los laterales se realiza la misma acción solo que en este caso invirtiendo el movimiento horizontal y además volteando la imagen horizontalmente para que tenga un mejor efecto este rebote.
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
Este método ocurre cuando hay una colisión entre le cursor y el target, consiste en que el target comience a rotar, para esto se usa la linea _pygame.transform.rotate_, en total rotara 360 grados, cuando alcance este valor,  _Dizzy_ volverá a tener un valor de 0, volviendo así a su estado original. 

Esta rotación es inicializada por otro método llamado _punched_, este método se activa al momento de existir una colisión.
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
            self.original = self.image
```

### Función Main
En esta función se inicia el programa, lo primero que se realiza esa la creación del área en la que se moverá el objeto, además en esta parte es que se selecciona el color de fondo. Se establecen los sonidos que se ejecutaran cuando el cursor llegue a hacer clic en el target o en caso de que falle.

Se crean objetos de las clases del cursor y del target, finalmente se detalla el evento _MOUSEBUTTONDOWN_, este evento es el que determina todas las acciones y métodos que se realizan en ambas clases en caso de que colisionen. En caso de ocurrir una colisión el target continuara moviéndose solo que rotando en si mismo (resultado del método _spin_) y se reproducirá el sonido cuando ocurre esta colisión.

El código de la función Main es el siguiente:
```py
def main():
    """this function is called when the program starts.
       it initializes everything it needs, then runs in
       a loop until the function returns."""
#Initialize Everything
    pygame.init()
    screen = pygame.display.set_mode((800, 600))
    pygame.display.set_caption('TE2003')
    pygame.mouse.set_visible(0)

#Create The Backgound
    background = pygame.Surface(screen.get_size())
    background = background.convert()
    background.fill((108, 239, 128))

#Put Text On The Background, Centered
    if pygame.font:
        font = pygame.font.Font(None, 36)
        text = font.render("Modulo 4 Act 5", 1, (10, 10, 10))
        textpos = text.get_rect(centerx=background.get_width()/2)
        background.blit(text, textpos)

#Display The Background
    screen.blit(background, (0, 0))
    pygame.display.flip()

#Prepare Game Objects
    clock = pygame.time.Clock()
    punch_sound = pygame.mixer.Sound(r'/home/drigor130/Descargas/Act5Mod4/Pac-Man.wav')
    whiff_sound = pygame.mixer.Sound(r'/home/drigor130/Descargas/Act5Mod4/Sword.wav')
    #
    # whiff_sound = pygame.mixer.music.play((r'C:\Users\L03038590\Documents\TE2003\mod4_linux_embebido\whiff.wav'))
    # punch_sound = pygame.mixer.music.play((r'C:\Users\L03038590\Documents\TE2003\mod4_linux_embebido\punch.wav'))
    chimp = Chimp()
    fist = Fist()
    allsprites = pygame.sprite.RenderPlain((fist, chimp))


#Main Loop
    going = True
    while going:
        clock.tick(60)

        #Handle Input Events
        for event in pygame.event.get():
            if event.type == QUIT:
                going = False
            elif event.type == KEYDOWN and event.key == K_ESCAPE:
                going = False
            elif event.type == MOUSEBUTTONDOWN:
                if fist.punch(chimp):
                    punch_sound.play() #punch
                    chimp.punched()
                else:
                    whiff_sound.play() #miss
            elif event.type == MOUSEBUTTONUP:
                fist.unpunch()

        allsprites.update()

        #Draw Everything
        screen.blit(background, (0, 0))
        allsprites.draw(screen)
        pygame.display.flip()

    pygame.quit()

#Game Over


#this calls the 'main' function when this script is executed
if __name__ == '__main__':
    main()
```
El resultado final de todo el código es la siguiente aplicación:
![2022-05-30-074522_1280x720_scrot](https://user-images.githubusercontent.com/100871742/171087155-0ed1beea-b425-44f0-a0d5-0601e492a62c.png)

## Icono de Escritorio
Para las creación del icono se utilizo otro archivo colocado en la carpeta _Desktop_ de la Raspberry, este consiste en un archivo ejecutable, este archivo _sh_ contiene la linea _cd /home/drigor130/Descargas/Act5Mod4_ y la linea _python3 Mod4Act5.py_ que como se pueden apreciar son comandos  de la terminal que buscan el archivo que contiene el código anteriormente descrito y posteriormente se ejecuta en la terminal.

Finalmente con el archivo llamado _POC MAN_ se selecciona este archivo ejecutable que contiene los comandos de la terminal y lo selecciona como el ejecutable, de la misma manera ser selecciona la dirección del icono y con esto la aplicación ya puede ejecutarse directamente desde el escritorio quedando de la siguiente manera. 
![2022-05-30-075531_1280x720_scrot](https://user-images.githubusercontent.com/100871742/171087182-356193f5-edf4-477a-907e-901cfe921c2b.png)
# Conclusión
Esta actividad fue bastante interesante, permito el conocer algunas funcionas bastante útiles al momento de crear aplicaciones usando Python ademas de algunos eventos que son bastante útiles como lo son el uso del mouse en ciertas zonas y que el mismo cursor sea el que interactivo con la aplicación llama bastante la atención, de igual manera la implementación de música a la aplicación se me hizo bastante interesante.

Finalmente quisiera destacar la creación del icono para el escritorio ya que el haber aprendido esto considero que es de suma importancia para futuros proyectos cion aspectos como un nombre y una imagen en particular. Sin duda esta actividad dejo bastantes aprendizajes.
