import sys
import pygame
import random
import math
from dataclasses import dataclass
from PyQt5 import QtWidgets
from PyQt5.QtWidgets import QWidget, QPushButton, QTextBrowser, QGridLayout, QApplication
from PyQt5.QtCore import QTimer
from PyQt5.QtGui import QIcon, QPixmap, QCursor, QPalette, QBrush

pygame.init()

pygame.mixer.music.load(r"sucai/Dynamic Love2.mp3")
pygame.mixer.music.play(-1) 

click_sound = pygame.mixer.Sound("sucai/click_sound.wav") 

bg_image = pygame.image.load("sucai/background2.jpg")

screen = pygame.display.set_mode((bg_image.get_width(), bg_image.get_height()))

enemy_image = pygame.image.load("sucai/mole_with_backgroud1.png")
enemy_image = pygame.transform.scale(enemy_image, (enemy_image.get_width() // 5, enemy_image.get_height() // 5))

flattened_enemy_image = pygame.image.load("sucai/mole_flat.png")
flattened_enemy_image = pygame.transform.scale(flattened_enemy_image, (flattened_enemy_image.get_width() // 5, flattened_enemy_image.get_height() // 5))

bomb_image = pygame.image.load("sucai/bomb.png")
bomb_image = pygame.transform.scale(bomb_image, (bomb_image.get_width() // 5, bomb_image.get_height() // 5))

explosion_image = pygame.image.load("sucai/explosion2.png")
explosion_image = pygame.transform.scale(explosion_image, (explosion_image.get_width() // 5, explosion_image.get_height() // 5))

hammer_up_image = pygame.image.load("sucai/up3.png")
hammer_down_image = pygame.image.load("sucai/down3.png")

hit_sound = pygame.mixer.Sound("sucai/hit_sound.wav")
explosion_sound = pygame.mixer.Sound("sucai/explosion_sound.wav")

pygame.mouse.set_visible(True)

start_image = pygame.image.load("sucai/START1.jpg")
start_button_rect = pygame.Rect((screen.get_width() // 2 - 100, screen.get_height() // 2 + 220), (200, 50))

try:
    with open("highscore.txt", "r") as file:
        high_score = int(file.read().strip())
except:
    high_score = 0

score_value = 0
font = pygame.font.Font('freesansbold.ttf', 32)
countdown_font = pygame.font.Font('freesansbold.ttf', 64)

textX = 10
textY = 10

enemies = []
bombs = []

NUM_COL = 4
NUM_ROW = 3

ENEMY_LIFE_SPAN = 5 * 1000 
BOMB_LIFE_SPAN = 2 * 500 

@dataclass
class Enemy:
    x: int
    y: int
    life: int = ENEMY_LIFE_SPAN
    alpha: int = 255
    hit: bool = False

@dataclass
class Bomb:
    x: int
    y: int
    life: int = BOMB_LIFE_SPAN
    alpha: int = 255
    exploded: bool = False

ENEMY_RADIUS = min(enemy_image.get_width(), enemy_image.get_height()) // 2.5
BOMB_RADIUS = min(bomb_image.get_width(), bomb_image.get_height()) // 2.5
GENERATE_ENEMY = pygame.USEREVENT + 1
AGE_ENEMY = pygame.USEREVENT + 2
GENERATE_BOMB = pygame.USEREVENT + 5
AGE_BOMB = pygame.USEREVENT + 6

possible_enemy_pos = [
    (160, 150), (410, 150), (655, 150), (905, 150),
    (160, 300), (410, 300), (655, 300), (905, 300),
    (160, 457), (410, 457), (655, 457), (905, 457)
]

def check_exist(pos, entities):
    for entity in entities:
        if pos == (entity.x, entity.y):
            return True
    return False

def generate_next_enemy_pos():
    new_pos = ()
    while True:
        grid_index = random.randint(0, NUM_ROW * NUM_COL - 1)
        new_pos = possible_enemy_pos[grid_index]
        if not check_exist(new_pos, enemies) and not check_exist(new_pos, bombs):
            break
    return new_pos

def draw_entities():
    for enemy in enemies:
        if enemy.hit:
            image = flattened_enemy_image
        else:
            image = enemy_image
        
        image.set_alpha(enemy.alpha)
        screen.blit(image, (enemy.x, enemy.y))
    
    for bomb in bombs:
        if bomb.exploded:
            image = explosion_image
        else:
            image = bomb_image
        
        image.set_alpha(bomb.alpha)
        screen.blit(image, (bomb.x, bomb.y))

def show_score(x, y):
    global score_value
    score = font.render("Score: " + str(score_value), True, (255, 255, 255))
    screen.blit(score, (x, y))

def show_high_score(x, y):
    high_score_text = font.render("High Score: " + str(high_score), True, (255, 255, 255))
    screen.blit(high_score_text, (x, y))

def show_countdown(count):
    countdown_text = countdown_font.render(str(count), True, (255, 0, 0))
    screen.blit(countdown_text, (screen.get_width() // 2 - countdown_text.get_width() // 2, screen.get_height() // 2 - countdown_text.get_height() // 2))

def show_start_text():
    start_text = countdown_font.render("START!", True, (0, 255, 0))
    screen.blit(start_text, (screen.get_width() // 2 - start_text.get_width() // 2, screen.get_height() // 2 - start_text.get_height() // 2))

def show_game_over(score):
    overlay = pygame.Surface((screen.get_width(), screen.get_height()))
    overlay.set_alpha(128)
    overlay.fill((0, 0, 0))
    screen.blit(overlay, (0, 0))

    game_over_text = countdown_font.render("Game Over", True, (255, 255, 255))
    screen.blit(game_over_text, (screen.get_width() // 2 - game_over_text.get_width() // 2, screen.get_height() // 2 - game_over_text.get_height() // 2 - 100))

    score_text = font.render("Your Score: " + str(score), True, (255, 255, 255))
    screen.blit(score_text, (screen.get_width() // 2 - score_text.get_width() // 2, screen.get_height() // 2 - score_text.get_height() // 2))

    retry_button_rect = pygame.Rect((screen.get_width() // 2 - 100, screen.get_height() // 2 + 100), (200, 50))
    pygame.draw.rect(screen, (255, 255, 255), retry_button_rect, 2)
    retry_text = font.render("Restart", True, (255, 255, 255))
    screen.blit(retry_text, (retry_button_rect.x + 30, retry_button_rect.y + 10))

    back_button_rect = pygame.Rect((screen.get_width() // 2 - 100, screen.get_height() // 2 + 180), (200, 50))
    pygame.draw.rect(screen, (255, 255, 255), back_button_rect, 2)
    back_text = font.render("Back", True, (255, 255, 255))
    screen.blit(back_text, (back_button_rect.x + 60, back_button_rect.y + 10))

    return retry_button_rect, back_button_rect

def show_time(x, y):
    global game_time
    time_text = font.render("Time: " + str(game_time), True, (255, 255, 255))
    screen.blit(time_text, (x, y))

def show_volume(x, y):
    global volume_level
    volume_text = font.render("Volume: " + str(volume_level) + "%", True, (255, 255, 255))
    screen.blit(volume_text, (x, y))

def check_collision(clickX, clickY, entityX, entityY, radius):
    entityX, entityY = entityX + radius, entityY + radius
    distance = math.sqrt(math.pow(entityX - clickX, 2) + (math.pow(entityY - clickY, 2)))
    return distance < radius

def check_entities_collision(click_pos, entities, is_bomb=False):
    global score_value
    for entity in entities:
        if check_collision(click_pos[0], click_pos[1], entity.x, entity.y, ENEMY_RADIUS if not is_bomb else BOMB_RADIUS):
            if is_bomb and not entity.exploded:
                score_value -= 1
                entity.exploded = True
                explosion_sound.play()
            elif not is_bomb and not entity.hit:
                score_value += 1
                entity.hit = True
                hit_sound.play()
            break

def age_entities(entities, is_bomb=False):
    for entity in entities:
        entity.life -= 1000
        if (entity.hit if not is_bomb else entity.exploded):
            entity.alpha = max(0, entity.alpha - 150)

def remove_died_entities(entities):
    for entity in entities:
        if entity.life <= 0 or entity.alpha == 0:
            entities.remove(entity)

def handle_music_button(pos):
    global music_on
    if music_button_rect.collidepoint(pos):
        if music_on:
            pygame.mixer.music.pause()
        else:
            pygame.mixer.music.unpause()
        music_on = not music_on

def handle_volume_buttons(pos):
    global volume_level
    if volume_up_button_rect.collidepoint(pos):
        volume_level = min(100, volume_level + 10)
    elif volume_down_button_rect.collidepoint(pos):
        volume_level = max(0, volume_level - 10)
    pygame.mixer.music.set_volume(volume_level / 100.0)

def update_intervals():
    global APPEAR_INTERVAL, AGE_INTERVAL, BOMB_INTERVAL, AGE_BOMB_INTERVAL
    APPEAR_INTERVAL = max(500, 1000 * (game_time / 60))
    AGE_INTERVAL = max(500, 1000 * (game_time / 60))
    BOMB_INTERVAL = max(1000, 2000 * (game_time / 60))
    AGE_BOMB_INTERVAL = max(1000, 2000 * (game_time / 60))
    pygame.time.set_timer(GENERATE_ENEMY, int(APPEAR_INTERVAL))
    pygame.time.set_timer(AGE_ENEMY, int(AGE_INTERVAL))
    pygame.time.set_timer(GENERATE_BOMB, int(BOMB_INTERVAL))
    pygame.time.set_timer(AGE_BOMB, int(AGE_BOMB_INTERVAL))

def reset_game_state():
    global score_value, countdown, game_started, game_over, countdown_started, game_time, enemies, bombs
    score_value = 0
    countdown = 3
    game_time = 60
    game_started = False
    game_over = False
    countdown_started = False
    enemies.clear()
    bombs.clear()
    pygame.time.set_timer(COUNTDOWN_EVENT, 0)
    pygame.time.set_timer(GAME_TIME_EVENT, 1000)

running = True
countdown = 3
game_started = False
game_over = False
countdown_started = False
game_time = 60
volume_level = 50  

COUNTDOWN_EVENT = pygame.USEREVENT + 3
GAME_TIME_EVENT = pygame.USEREVENT + 4
pygame.time.set_timer(GAME_TIME_EVENT, 1000)

hammer_image = hammer_up_image

music_button_rect = pygame.Rect(screen.get_width() - 120, screen.get_height() - 60, 100, 40)
volume_up_button_rect = pygame.Rect(screen.get_width() - 120, screen.get_height() - 120, 50, 40)
volume_down_button_rect = pygame.Rect(screen.get_width() - 60, screen.get_height() - 120, 50, 40)
music_on = True
while running:
    screen.fill((255, 255, 255))
    for event in pygame.event.get():
        hammer_visible=False
        if event.type == pygame.QUIT:
            running = False
        if event.type == pygame.MOUSEBUTTONDOWN:
            click_pos = pygame.mouse.get_pos()
            if not game_started and not game_over and start_button_rect.collidepoint(click_pos):
                click_sound.play()  
                reset_game_state()
                countdown_started = True
                pygame.time.set_timer(COUNTDOWN_EVENT, 1000)
            elif game_started:
                check_entities_collision(click_pos, enemies)
                check_entities_collision(click_pos, bombs, is_bomb=True)
                hammer_image = hammer_down_image
            elif game_over:
                if retry_button_rect.collidepoint(click_pos):
                    click_sound.play()  
                    reset_game_state()
                    countdown_started = True
                    pygame.time.set_timer(COUNTDOWN_EVENT, 1000)
                elif back_button_rect.collidepoint(click_pos):
                    click_sound.play()  
                    reset_game_state()
            handle_music_button(click_pos)
            handle_volume_buttons(click_pos)  
            if music_button_rect.collidepoint(click_pos):  
                click_sound.play() 
        if event.type == pygame.MOUSEBUTTONUP:
            hammer_image = hammer_up_image
        if event.type == AGE_ENEMY and game_started:
            age_entities(enemies)
            remove_died_entities(enemies)
        if event.type == GENERATE_ENEMY and game_started:
            if len(enemies) < NUM_COL * NUM_ROW:
                new_pos = generate_next_enemy_pos()
                enemies.append(Enemy(new_pos[0], new_pos[1]))
        if event.type == AGE_BOMB and game_started:
            age_entities(bombs, is_bomb=True)
            remove_died_entities(bombs)
        if event.type == GENERATE_BOMB and game_started:
            if len(bombs) < NUM_COL * NUM_ROW // 2:
                new_pos = generate_next_enemy_pos()
                bombs.append(Bomb(new_pos[0], new_pos[1]))
        if event.type == COUNTDOWN_EVENT:
            if countdown > 0:
                countdown -= 1
            else:
                game_started = True
                countdown_started = False
                pygame.time.set_timer(COUNTDOWN_EVENT, 0)
        if event.type == GAME_TIME_EVENT and game_started:
            if game_time > 0:
                game_time -= 1
                update_intervals()
            else:
                game_started = False
                game_over = True
                if score_value > high_score:
                    high_score = score_value
                    with open("highscore.txt", "w") as file:
                        file.write(str(high_score))

    if countdown_started:
        pygame.mouse.set_visible(False)
        screen.blit(bg_image, (0, 0))
        show_countdown(countdown)
    elif game_started:
        screen.blit(bg_image, (0, 0))
        draw_entities()
        show_score(textX, textY)
        show_time(screen.get_width() - 150, textY)
    elif game_over:
        screen.blit(bg_image, (0, 0))
        retry_button_rect, back_button_rect = show_game_over(score_value)
    else:
        screen.blit(start_image, (0, 0))
        pygame.draw.rect(screen, (0, 0, 0), start_button_rect, 2)
        start_text = font.render(" ", True, (255, 255, 255))
        screen.blit(start_text, (start_button_rect.x + 20, start_button_rect.y + 10))
        show_high_score(textX, textY + 50)

    volume_up_text = font.render("+", True, (255, 255, 255))
    volume_down_text = font.render("-", True, (255, 255, 255))
    pygame.draw.rect(screen, (0, 0, 0), volume_up_button_rect)
    pygame.draw.rect(screen, (0, 0, 0), volume_down_button_rect)
    screen.blit(volume_up_text, (volume_up_button_rect.x + 10, volume_up_button_rect.y + 5))
    screen.blit(volume_down_text, (volume_down_button_rect.x + 10, volume_down_button_rect.y + 5))
    show_volume(screen.get_width() - 120, screen.get_height() - 160)

    hammer_pos = pygame.mouse.get_pos()
    screen.blit(hammer_image, (hammer_pos[0] - hammer_image.get_width() // 2, hammer_pos[1] - hammer_image.get_height() // 2))

    music_button_text = font.render("ON" if music_on else "OFF", True, (255, 255, 255))
    pygame.draw.rect(screen, (0, 0, 0), music_button_rect)
    screen.blit(music_button_text, (music_button_rect.x + 10, music_button_rect.y + 5))



    pygame.display.update()

pygame.quit()
