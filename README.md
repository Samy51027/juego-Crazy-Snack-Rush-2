# juego-Crazy-Snack-Rush-2
import pygame
import sys
import random

# Inicialización
pygame.init()
ANCHO, ALTO = 800, 600
pantalla = pygame.display.set_mode((ANCHO, ALTO))
pygame.display.set_caption("Rio Koi - Crazy Snack Rush")

# Paleta de colores Rio Koi
ORO_FAROLA = (255, 214, 102)
ROJO_KOI = (200, 40, 40)
NEGRO_FONDO = (15, 15, 20)
BLANCO_TEXTO = (240, 240, 240)

# Fuentes
fuente_logo = pygame.font.SysFont("Verdana", 80, bold=True)
fuente_texto = pygame.font.SysFont("Verdana", 24)

def dibujar_farola(x, y, intensidad):
    # Dibuja una farola simple que brilla
    color = (intensidad, intensidad // 1.5, 50)
    pygame.draw.rect(pantalla, color, (x, y, 40, 60), border_radius=5)
    pygame.draw.line(pantalla, (50, 50, 50), (x + 20, y), (x + 20, y - 20), 3)

def pantalla_inicio():
    reloj = pygame.time.Clock()
    
    while True:
        pantalla.fill(NEGRO_FONDO)
        
        # Efecto de parpadeo de farolas
        brillo = random.randint(200, 255)
        dibujar_farola(100, 100, brillo)
        dibujar_farola(650, 100, brillo)

        # Título y subtítulo
        texto_nombre = fuente_logo.render("RIO KOI", True, ROJO_KOI)
        texto_historia = fuente_texto.render("Dos amigos, un sueño, mucha comida.", True, ORO_FAROLA)
        
        pantalla.blit(texto_nombre, (ANCHO//2 - texto_nombre.get_width()//2, 200))
        pantalla.blit(texto_historia, (ANCHO//2 - texto_historia.get_width()//2, 300))
        
        # Instrucción
        texto_play = fuente_texto.render("Presiona ENTER para abrir el negocio", True, BLANCO_TEXTO)
        pantalla.blit(texto_play, (ANCHO//2 - texto_play.get_width()//2, 450))

        for evento in pygame.event.get():
            if evento.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
            if evento.type == pygame.KEYDOWN:
                if evento.key == pygame.K_RETURN:
                    return # Inicia el juego

        pygame.display.flip()
        reloj.tick(30)

if __name__ == "__main__":
    pantalla_inicio()
    print("Bienvenidos a Rio Koi")
