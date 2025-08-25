# Football-Game
Beginner Pygame project: control a player, score goals, and beat AI opponents.
import pygame
import random

# Initialize pygame
pygame.init()

# Window size
width, height = 800, 600
win = pygame.display.set_mode((width, height))
pygame.display.set_caption("Football Game")

# Colors
white = (255, 255, 255)
green = (0, 200, 0)
red = (200, 0, 0)
blue = (0, 0, 200)

# Game settings
player_size = 30
ball_size = 20
fps = 60

# Player and ball setup
p1 = pygame.Rect(100, height // 2, player_size, player_size)
ball = pygame.Rect(width // 2, height // 2, ball_size, ball_size)

# Opponents
opponents = []
for i in range(3):
    opponents.append(pygame.Rect(random.randint(400, 700),
                                 random.randint(50, 550),
                                 player_size, player_size))

# Score & possession tracking
score = 0
possession = 0
clock = pygame.time.Clock()
start_time = pygame.time.get_ticks()

# Font for score display
font = pygame.font.SysFont(None, 36)

# Game loop
run = True
while run:
    clock.tick(fps)

    # Handle quit event
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            run = False

    # Player movement
    keys = pygame.key.get_pressed()
    if keys[pygame.K_w]:
        p1.y -= 5
    if keys[pygame.K_s]:
        p1.y += 5
    if keys[pygame.K_a]:
        p1.x -= 5
    if keys[pygame.K_d]:
        p1.x += 5

    # Keep player on screen
    if p1.x < 0:
        p1.x = 0
    if p1.x > width - player_size:
        p1.x = width - player_size
    if p1.y < 0:
        p1.y = 0
    if p1.y > height - player_size:
        p1.y = height - player_size

    # AI opponents move toward ball
    for enemy in opponents:
        if enemy.x > ball.x:
            enemy.x -= 3
        if enemy.x < ball.x:
            enemy.x += 3
        if enemy.y > ball.y:
            enemy.y -= 3
        if enemy.y < ball.y:
            enemy.y += 3

    # Player picks up ball
    if p1.colliderect(ball):
        possession += 1
        ball.x = p1.x + 10
        ball.y = p1.y + 10

    # Score when ball reaches right side
    if ball.x > width - 50:
        score += 1
        ball.x = width // 2
        ball.y = height // 2

    # Draw everything
    win.fill(green)
    pygame.draw.rect(win, blue, p1)   # Player
    pygame.draw.rect(win, red, ball)  # Ball
    for enemy in opponents:           # Opponents
        pygame.draw.rect(win, white, enemy)

    # Display score and time
    secs = (pygame.time.get_ticks() - start_time) // 1000
    score_text = font.render("Score: " + str(score), True, white)
    timer_text = font.render("Time: " + str(secs), True, white)
    win.blit(score_text, (10, 10))
    win.blit(timer_text, (680, 10))

    pygame.display.update()

# Game over stats
end_time = (pygame.time.get_ticks() - start_time) // 1000
possession_percent = 0
if end_time > 0:
    possession_percent = round((possession / fps) / end_time * 100, 2)

print("Game Over!")
print("Goals:", score)
print("Ball Possession:", possession_percent, "%")
print("Total Time:", end_time, "seconds")

pygame.quit()
