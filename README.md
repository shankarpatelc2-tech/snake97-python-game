import pygame
import random

pygame.init()

width = 500
height = 400
screen = pygame.display.set_mode((width, height))
pygame.display.set_caption("Simple Snake Game")

clock = pygame.time.Clock()
snake_size = 10
snake_speed = 10

x = width // 2
y = height // 2
dx = 0
dy = 0

snake = []
length = 1

food_x = random.randrange(0, width - snake_size, snake_size)
food_y = random.randrange(0, height - snake_size, snake_size)

run = True
while run:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            run = False

        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                dx = -snake_size
                dy = 0
            if event.key == pygame.K_RIGHT:
                dx = snake_size
                dy = 0
            if event.key == pygame.K_UP:
                dy = -snake_size
                dx = 0
            if event.key == pygame.K_DOWN:
                dy = snake_size
                dx = 0

    x += dx
    y += dy

    # border hit
    if x < 0 or x >= width or y < 0 or y >= height:
        run = False

    screen.fill((0, 0, 0))

    # food
    pygame.draw.rect(screen, (255, 0, 0), (food_x, food_y, snake_size, snake_size))

    # snake
    snake.append([x, y])
    if len(snake) > length:
        del snake[0]

    for part in snake:
        pygame.draw.rect(screen, (0, 255, 0), (part[0], part[1], snake_size, snake_size))

    # eat food
    if x == food_x and y == food_y:
        length += 1
        food_x = random.randrange(0, width - snake_size, snake_size)
        food_y = random.randrange(0, height - snake_size, snake_size)

    pygame.display.update()
    clock.tick(snake_speed)

pygame.quit()
