"""
╔══════════════════════════════════════════════════════════════════╗
║              NEBULA ASSAULT  —  Advanced Space Shooter           ║
║                                                                  ║
║  Install:  pip install pygame                                    ║
║  Run:      python nebula_assault.py                              ║
║                                                                  ║
║  Controls:                                                       ║
║    WASD / Arrow Keys  — Move                                     ║
║    SPACE              — Shoot                                    ║
║    SHIFT              — Dash                                     ║
║    ESC                — Pause / Menu                             ║
╚══════════════════════════════════════════════════════════════════╝
"""

import pygame
import random
import math
import sys
import time
from dataclasses import dataclass, field
from typing import List, Tuple, Optional

# ─── INIT ─────────────────────────────────────────────────────────────────────
pygame.init()
pygame.mixer.init(frequency=44100, size=-16, channels=2, buffer=512)

W, H = 1100, 750
FPS  = 60

screen = pygame.display.set_mode((W, H))
pygame.display.set_caption("NEBULA ASSAULT")
clock  = pygame.time.Clock()

# ─── COLORS ───────────────────────────────────────────────────────────────────
BLACK       = (0,   0,   0)
WHITE       = (255, 255, 255)
DEEP_SPACE  = (4,   6,  20)
CYAN        = (0,   220, 255)
CYAN_DIM    = (0,   100, 140)
BLUE        = (30,  80,  255)
PURPLE      = (140, 0,   255)
MAGENTA     = (255, 0,   180)
RED         = (255, 30,  30)
ORANGE      = (255, 140, 0)
YELLOW      = (255, 230, 0)
GREEN       = (0,   255, 100)
PINK        = (255, 80,  160)
GREY        = (60,  70,  90)
DARK_GREY   = (20,  25,  40)


# ─── SOUND GENERATOR (no files needed) ───────────────────────────────────────
def make_sound(freq=440, duration=0.1, wave="sine", volume=0.3):
    sample_rate = 44100
    n_samples   = int(sample_rate * duration)
    buf = []
    for i in range(n_samples):
        t = i / sample_rate
        if wave == "sine":
            v = math.sin(2 * math.pi * freq * t)
        elif wave == "square":
            v = 1.0 if math.sin(2 * math.pi * freq * t) > 0 else -1.0
        elif wave == "noise":
            v = random.uniform(-1, 1)
        else:
            v = 0
        fade = min(1.0, (n_samples - i) / (sample_rate * 0.02))
        buf.append(int(v * volume * 32767 * fade))

    arr = pygame.sndarray.make_sound(
        pygame.array.array("h", buf * 2 if pygame.mixer.get_init()[2] == 2 else buf)
        if False else None
    ) if False else None
    return None   # Sounds disabled for portability; swap in real sfx if desired


# ─── FONT ─────────────────────────────────────────────────────────────────────
def font(size, bold=False):
    try:
        return pygame.font.SysFont("Consolas", size, bold=bold)
    except Exception:
        return pygame.font.Font(None, size)

F_TINY   = font(14)
F_SMALL  = font(18)
F_MED    = font(24, bold=True)
F_LARGE  = font(40, bold=True)
F_TITLE  = font(72, bold=True)
F_HUD    = font(20, bold=True)


# ─── HELPERS ──────────────────────────────────────────────────────────────────
def lerp(a, b, t):      return a + (b - a) * t
def clamp(v, lo, hi):   return max(lo, min(hi, v))
def dist(a, b):         return math.hypot(a[0]-b[0], a[1]-b[1])
def angle_to(src, dst): return math.atan2(dst[1]-src[1], dst[0]-src[0])

def draw_text(surf, text, fnt, color, cx, cy, alpha=255):
    s = fnt.render(text, True, color)
    s.set_alpha(alpha)
    surf.blit(s, (cx - s.get_width()//2, cy - s.get_height()//2))

def glow_circle(surf, color, center, radius, alpha=80):
    glow = pygame.Surface((radius*2, radius*2), pygame.SRCALPHA)
    for r in range(radius, 0, -2):
        a = int(alpha * (1 - r/radius) ** 1.5)
        pygame.draw.circle(glow, (*color, a), (radius, radius), r)
    surf.blit(glow, (center[0]-radius, center[1]-radius),
              special_flags=pygame.BLEND_RGBA_ADD)

def draw_health_bar(surf, x, y, w, h, pct, color_hi, color_lo=RED, bg=DARK_GREY):
    pygame.draw.rect(surf, bg, (x, y, w, h), border_radius=4)
    fill_w = int(w * pct)
    col = tuple(int(lerp(color_lo[i], color_hi[i], pct)) for i in range(3))
    if fill_w > 0:
        pygame.draw.rect(surf, col, (x, y, fill_w, h), border_radius=4)
    pygame.draw.rect(surf, GREY, (x, y, w, h), 1, border_radius=4)


# ─── STAR FIELD ───────────────────────────────────────────────────────────────
class StarField:
    def __init__(self, n=250):
        self.stars = []
        for _ in range(n):
            x     = random.randint(0, W)
            y     = random.randint(0, H)
            speed = random.uniform(0.2, 2.5)
            size  = random.uniform(0.5, 2.2)
            bright= random.randint(80, 220)
            color = random.choice([
                (bright, bright, bright),
                (bright, bright, 255),
                (255,    bright, bright),
                (bright, 255,    bright),
            ])
            self.stars.append([x, y, speed, size, color])

    def update(self, speed_mult=1.0):
        for s in self.stars:
            s[1] += s[2] * speed_mult
            if s[1] > H + 5:
                s[1] = -5
                s[0] = random.randint(0, W)

    def draw(self, surf):
        for s in self.stars:
            r = int(s[3])
            if r <= 1:
                surf.set_at((int(s[0]), int(s[1])), s[4])
            else:
                pygame.draw.circle(surf, s[4], (int(s[0]), int(s[1])), r)


# ─── PARTICLE ─────────────────────────────────────────────────────────────────
class Particle:
    __slots__ = ["x","y","vx","vy","life","max_life","color","size","gravity","fade"]
    def __init__(self, x, y, vx, vy, life, color, size=3, gravity=0.0, fade=True):
        self.x, self.y = x, y
        self.vx, self.vy = vx, vy
        self.life = self.max_life = life
        self.color  = color
        self.size   = size
        self.gravity= gravity
        self.fade   = fade

    def update(self):
        self.x  += self.vx
        self.y  += self.vy
        self.vy += self.gravity
        self.vx *= 0.97
        self.life -= 1

    def draw(self, surf):
        alpha = self.life / self.max_life if self.fade else 1.0
        size  = max(1, int(self.size * alpha))
        col   = tuple(int(c * alpha) for c in self.color)
        pygame.draw.circle(surf, col, (int(self.x), int(self.y)), size)

    @property
    def dead(self): return self.life <= 0


class ParticleSystem:
    def __init__(self):
        self.particles: List[Particle] = []

    def emit(self, x, y, color, n=8, speed=3.0, life=30, size=3,
             spread=math.pi*2, direction=0, gravity=0.05, fade=True):
        for _ in range(n):
            angle = direction + random.uniform(-spread/2, spread/2)
            spd   = random.uniform(speed*0.3, speed)
            vx    = math.cos(angle) * spd
            vy    = math.sin(angle) * spd
            life_ = int(life * random.uniform(0.6, 1.4))
            sz    = size * random.uniform(0.5, 1.5)
            self.particles.append(Particle(x, y, vx, vy, life_, color, sz, gravity, fade))

    def explosion(self, x, y, color1, color2, n=40):
        for _ in range(n):
            angle = random.uniform(0, math.pi*2)
            spd   = random.uniform(1, 8)
            col   = random.choice([color1, color2, WHITE])
            life  = random.randint(20, 60)
            sz    = random.uniform(2, 6)
            self.particles.append(Particle(
                x, y, math.cos(angle)*spd, math.sin(angle)*spd,
                life, col, sz, 0.1
            ))

    def update(self):
        self.particles = [p for p in self.particles if not p.dead]
        for p in self.particles:
            p.update()

    def draw(self, surf):
        for p in self.particles:
            p.draw(surf)


# ─── BULLET ───────────────────────────────────────────────────────────────────
class Bullet:
    def __init__(self, x, y, angle, speed, damage, color, size=4,
                 is_enemy=False, trail=True):
        self.x, self.y = x, y
        self.vx  = math.cos(angle) * speed
        self.vy  = math.sin(angle) * speed
        self.dmg = damage
        self.color  = color
        self.size   = size
        self.enemy  = is_enemy
        self.trail  = trail
        self.alive  = True
        self.trail_pts: List[Tuple] = []

    def update(self):
        if self.trail:
            self.trail_pts.append((self.x, self.y))
            if len(self.trail_pts) > 8:
                self.trail_pts.pop(0)
        self.x += self.vx
        self.y += self.vy
        if self.x < -20 or self.x > W+20 or self.y < -20 or self.y > H+20:
            self.alive = False

    def draw(self, surf):
        if self.trail and len(self.trail_pts) > 1:
            for i, pt in enumerate(self.trail_pts):
                alpha = i / len(self.trail_pts)
                r = max(1, int(self.size * alpha * 0.6))
                col = tuple(int(c * alpha * 0.6) for c in self.color)
                pygame.draw.circle(surf, col, (int(pt[0]), int(pt[1])), r)
        glow_circle(surf, self.color, (int(self.x), int(self.y)),
                    self.size * 4, alpha=60)
        pygame.draw.circle(surf, self.color, (int(self.x), int(self.y)), self.size)
        pygame.draw.circle(surf, WHITE, (int(self.x), int(self.y)), max(1, self.size-2))

    @property
    def rect(self):
        return pygame.Rect(self.x-self.size, self.y-self.size,
                           self.size*2, self.size*2)


# ─── POWER-UPS ────────────────────────────────────────────────────────────────
POWERUP_TYPES = {
    "triple":  (CYAN,   "✦ TRIPLE SHOT",  "T"),
    "rapid":   (YELLOW, "⚡ RAPID FIRE",   "R"),
    "shield":  (GREEN,  "◈ SHIELD",        "S"),
    "nuke":    (ORANGE, "☢ NUKE",          "N"),
    "health":  (PINK,   "♥ HEALTH",        "H"),
    "laser":   (PURPLE, "▮ LASER",         "L"),
}

class PowerUp:
    def __init__(self, x, y, kind):
        self.x, self.y = x, y
        self.kind  = kind
        self.color = POWERUP_TYPES[kind][0]
        self.label = POWERUP_TYPES[kind][2]
        self.alive = True
        self.t     = 0
        self.vy    = 1.5

    def update(self):
        self.y += self.vy
        self.t += 0.07
        if self.y > H + 40:
            self.alive = False

    def draw(self, surf):
        bob_y = self.y + math.sin(self.t) * 5
        glow_circle(surf, self.color, (int(self.x), int(bob_y)), 28, alpha=100)
        pygame.draw.circle(surf, DARK_GREY, (int(self.x), int(bob_y)), 20)
        pygame.draw.circle(surf, self.color, (int(self.x), int(bob_y)), 20, 2)
        txt = F_MED.render(self.label, True, self.color)
        surf.blit(txt, (self.x - txt.get_width()//2, bob_y - txt.get_height()//2))

    @property
    def rect(self):
        return pygame.Rect(self.x-20, self.y-20, 40, 40)


# ─── PLAYER SHIP ──────────────────────────────────────────────────────────────
class Player:
    def __init__(self):
        self.x = W / 2
        self.y = H - 100
        self.vx = self.vy = 0.0
        self.speed  = 5.0
        self.hp     = 100
        self.max_hp = 100
        self.shield = 0
        self.alive  = True
        self.invincible     = 0
        self.shoot_cooldown = 0
        self.shoot_delay    = 12
        self.dash_cd        = 0
        self.dash_vel       = (0, 0)
        self.dash_time      = 0

        # Power-up states
        self.triple = 0
        self.rapid  = 0
        self.laser  = 0
        self.laser_charge = 0

        self.angle  = 0.0   # tilt for banking feel
        self.thrust_particles = []
        self.trail: List = []

    def handle_input(self, keys, particles):
        dx = dy = 0
        if keys[pygame.K_LEFT]  or keys[pygame.K_a]: dx -= 1
        if keys[pygame.K_RIGHT] or keys[pygame.K_d]: dx += 1
        if keys[pygame.K_UP]    or keys[pygame.K_w]: dy -= 1
        if keys[pygame.K_DOWN]  or keys[pygame.K_s]: dy += 1

        self.angle = lerp(self.angle, dx * 18, 0.15)

        if self.dash_time > 0:
            self.x += self.dash_vel[0]
            self.y += self.dash_vel[1]
            self.dash_time -= 1
        else:
            if dx != 0 or dy != 0:
                mag = math.hypot(dx, dy)
                self.vx = lerp(self.vx, dx / mag * self.speed, 0.2)
                self.vy = lerp(self.vy, dy / mag * self.speed, 0.2)
            else:
                self.vx *= 0.85
                self.vy *= 0.85
            self.x += self.vx
            self.y += self.vy

        # Dash
        if keys[pygame.K_LSHIFT] and self.dash_cd == 0 and (dx or dy):
            mag = math.hypot(dx, dy) or 1
            self.dash_vel = (dx/mag * 18, dy/mag * 18)
            self.dash_time = 10
            self.dash_cd   = 60
            for _ in range(20):
                particles.emit(self.x, self.y, CYAN, n=1, speed=5,
                               life=20, size=3, gravity=0)

        self.x = clamp(self.x, 30, W - 30)
        self.y = clamp(self.y, 30, H - 30)
        if self.dash_cd > 0: self.dash_cd -= 1

        # Engine trail
        self.trail.append((self.x, self.y + 22))
        if len(self.trail) > 14: self.trail.pop(0)

        # Thrust particles
        if dy < 0 or (dx == 0 and dy == 0 and False):
            spd_mult = 1.5 if dy < 0 else 0.4
            for ox in [-10, 0, 10]:
                particles.emit(
                    self.x + ox, self.y + 24,
                    random.choice([CYAN, BLUE, WHITE]),
                    n=1, speed=spd_mult * 3,
                    direction=math.pi/2, spread=0.4,
                    life=18, size=random.uniform(1, 3), gravity=0.05
                )

        if self.invincible > 0: self.invincible -= 1
        if self.shoot_cooldown > 0: self.shoot_cooldown -= 1
        if self.triple > 0: self.triple -= 1
        if self.rapid  > 0: self.rapid  -= 1
        if self.laser  > 0: self.laser  -= 1

    def shoot(self) -> List[Bullet]:
        delay = max(4, self.shoot_delay - (6 if self.rapid > 0 else 0))
        if self.shoot_cooldown > 0:
            return []
        self.shoot_cooldown = delay
        bullets = []
        if self.triple > 0:
            for ang in [-0.18, 0, 0.18]:
                bullets.append(Bullet(self.x, self.y - 20,
                                      -math.pi/2 + ang, 14, 10, CYAN))
        else:
            bullets.append(Bullet(self.x, self.y - 20, -math.pi/2, 14, 10, CYAN))
        return bullets

    def take_damage(self, dmg):
        if self.invincible > 0: return
        if self.shield > 0:
            self.shield = max(0, self.shield - dmg)
            return
        self.hp -= dmg
        self.invincible = 45
        if self.hp <= 0:
            self.hp    = 0
            self.alive = False

    def draw(self, surf):
        blink = self.invincible > 0 and (pygame.time.get_ticks() // 80) % 2 == 0
        if blink:
            return

        cx, cy = int(self.x), int(self.y)
        ang    = math.radians(self.angle)

        # Engine glow
        for ox, col in [(-10, CYAN), (10, CYAN)]:
            glow_circle(surf, col, (cx + ox, cy + 22), 18, alpha=80)

        # Trail
        for i, pt in enumerate(self.trail):
            alpha = i / len(self.trail)
            r = max(1, int(4 * alpha))
            col = tuple(int(c * alpha * 0.7) for c in CYAN)
            pygame.draw.circle(surf, col, (int(pt[0]), int(pt[1])), r)

        # Draw rotated ship polygon
        def rot(px, py):
            rx = px * math.cos(ang) - py * math.sin(ang)
            ry = px * math.sin(ang) + py * math.cos(ang)
            return (cx + rx, cy + ry)

        # Main body
        body = [rot(0,-26), rot(14,10), rot(8,18), rot(-8,18), rot(-14,10)]
        pygame.draw.polygon(surf, CYAN_DIM, body)
        pygame.draw.polygon(surf, CYAN, body, 2)

        # Wings
        left_wing  = [rot(-8,8), rot(-28,18), rot(-20,22), rot(-6,18)]
        right_wing = [rot(8,8),  rot(28,18),  rot(20,22),  rot(6,18)]
        pygame.draw.polygon(surf, BLUE, left_wing)
        pygame.draw.polygon(surf, BLUE, left_wing, 1)
        pygame.draw.polygon(surf, BLUE, right_wing)
        pygame.draw.polygon(surf, BLUE, right_wing, 1)

        # Cockpit
        pygame.draw.circle(surf, CYAN, rot(0, -12), 7)
        pygame.draw.circle(surf, WHITE, rot(0, -12), 4)

        # Weapon barrels
        for ox in [-6, 6]:
            pygame.draw.line(surf, GREY, rot(ox, -8), rot(ox, -28), 2)

        # Shield ring
        if self.shield > 0:
            alpha = min(255, self.shield * 3)
            glow_circle(surf, GREEN, (cx, cy), 40, alpha=80)
            pygame.draw.circle(surf, (*GREEN, alpha), (cx, cy), 38, 2)

        # Laser charge indicator
        if self.laser > 0:
            glow_circle(surf, PURPLE, (cx, cy), 35, alpha=60)


# ─── ENEMIES ──────────────────────────────────────────────────────────────────
class Enemy:
    KIND_DATA = {
        "scout":  {"hp":30,  "speed":2.5, "color":RED,    "score":100, "size":18},
        "heavy":  {"hp":80,  "speed":1.5, "color":ORANGE, "score":250, "size":26},
        "drone":  {"hp":20,  "speed":3.5, "color":MAGENTA,"score":150, "size":14},
        "sniper": {"hp":40,  "speed":1.8, "color":PURPLE, "score":200, "size":20},
    }

    def __init__(self, kind="scout", x=None, y=None):
        self.kind   = kind
        data        = self.KIND_DATA[kind]
        self.hp     = self.max_hp = data["hp"]
        self.speed  = data["speed"]
        self.color  = data["color"]
        self.score  = data["score"]
        self.size   = data["size"]
        self.x      = x if x else random.randint(60, W-60)
        self.y      = y if y else random.randint(-120, -40)
        self.alive  = True
        self.shoot_cd = random.randint(40, 120)
        self.t        = random.uniform(0, math.pi*2)
        self.vx       = 0.0
        self.vy       = self.speed
        self.home_y   = random.randint(80, 280)
        self.in_position = False
        self.angle    = 0.0

    def update(self, player_x, player_y) -> List[Bullet]:
        self.t += 0.03
        bullets = []

        if not self.in_position:
            self.vy = self.speed * 1.5
            self.y += self.vy
            if self.y >= self.home_y:
                self.in_position = True
        else:
            if self.kind == "scout":
                self.x += math.sin(self.t) * 2.5
                self.y += math.sin(self.t * 0.5) * 0.5
            elif self.kind == "heavy":
                tx = player_x
                self.x = lerp(self.x, tx, 0.01)
                self.y += math.sin(self.t * 0.3) * 0.4
            elif self.kind == "drone":
                self.x += math.sin(self.t * 2) * 4
                self.y += math.cos(self.t * 1.5) * 1.5
            elif self.kind == "sniper":
                self.x += math.sin(self.t * 0.8) * 1.5

        if self.y > H + 60:
            self.alive = False
            return bullets

        self.shoot_cd -= 1
        if self.shoot_cd <= 0 and self.in_position:
            self.shoot_cd = self.KIND_DATA[self.kind]["hp"] * 2 + random.randint(20, 60)
            angle = angle_to((self.x, self.y), (player_x, player_y))
            if self.kind == "heavy":
                for da in [-0.2, 0, 0.2]:
                    bullets.append(Bullet(self.x, self.y+self.size,
                                          angle+da, 5, 12, ORANGE, size=5,
                                          is_enemy=True))
            elif self.kind == "sniper":
                bullets.append(Bullet(self.x, self.y+self.size,
                                      angle, 12, 18, PURPLE, size=4,
                                      is_enemy=True))
            elif self.kind == "drone":
                bullets.append(Bullet(self.x, self.y+self.size,
                                      angle, 7, 8, MAGENTA, size=3,
                                      is_enemy=True))
            else:
                bullets.append(Bullet(self.x, self.y+self.size,
                                      angle, 6, 10, RED, size=4,
                                      is_enemy=True))
        return bullets

    def take_damage(self, dmg) -> bool:
        self.hp -= dmg
        if self.hp <= 0:
            self.alive = False
            return True
        return False

    def draw(self, surf):
        cx, cy = int(self.x), int(self.y)
        s = self.size
        col = self.color

        glow_circle(surf, col, (cx, cy), s + 8, alpha=50)

        if self.kind == "scout":
            pts = [(cx, cy-s), (cx+s, cy+s//2),
                   (cx, cy+s//3), (cx-s, cy+s//2)]
            pygame.draw.polygon(surf, tuple(c//3 for c in col), pts)
            pygame.draw.polygon(surf, col, pts, 2)
            pygame.draw.circle(surf, WHITE, (cx, cy), 5)

        elif self.kind == "heavy":
            rect = pygame.Rect(cx-s, cy-s, s*2, s*2)
            pygame.draw.rect(surf, tuple(c//3 for c in col), rect, border_radius=6)
            pygame.draw.rect(surf, col, rect, 2, border_radius=6)
            pygame.draw.rect(surf, col,
                             (cx-s-8, cy-s//2, 8, s), border_radius=2)
            pygame.draw.rect(surf, col,
                             (cx+s, cy-s//2, 8, s), border_radius=2)
            pygame.draw.circle(surf, ORANGE, (cx, cy), 8)

        elif self.kind == "drone":
            for i in range(6):
                ang = i * math.pi / 3 + self.t
                ex  = cx + math.cos(ang) * s
                ey  = cy + math.sin(ang) * s
                pygame.draw.line(surf, col, (cx, cy), (int(ex), int(ey)), 2)
                pygame.draw.circle(surf, col, (int(ex), int(ey)), 3)
            pygame.draw.circle(surf, MAGENTA, (cx, cy), 6)

        elif self.kind == "sniper":
            pts = [(cx, cy-s*1.5), (cx+s//2, cy),
                   (cx, cy+s//2), (cx-s//2, cy)]
            pygame.draw.polygon(surf, tuple(c//3 for c in col), pts)
            pygame.draw.polygon(surf, col, pts, 2)
            pygame.draw.line(surf, WHITE, (cx, cy-s*1.5), (cx, cy-s*2.2), 3)

        # HP bar
        bar_w = s * 2
        pct   = self.hp / self.max_hp
        draw_health_bar(surf, cx - bar_w//2, cy - s - 12,
                        bar_w, 5, pct, GREEN, RED)


# ─── BOSS ─────────────────────────────────────────────────────────────────────
class Boss:
    PHASES = [
        {"hp": 800, "color": RED,    "speed": 1.5, "name": "PHASE I"},
        {"hp": 600, "color": ORANGE, "speed": 2.2, "name": "PHASE II"},
        {"hp": 400, "color": PURPLE, "speed": 3.0, "name": "PHASE III"},
    ]

    def __init__(self, wave: int):
        self.x = W / 2
        self.y = -200
        self.phase_idx = min(wave // 5, 2)
        phase = self.PHASES[self.phase_idx]
        self.hp = self.max_hp = phase["hp"]
        self.color  = phase["color"]
        self.speed  = phase["speed"]
        self.name   = f"BOSS — {phase['name']}"
        self.alive  = True
        self.in_pos = False
        self.target_y = 160
        self.t      = 0.0
        self.shoot_cd = 0
        self.pattern  = 0
        self.size     = 70
        self.rage     = False

    def update(self, px, py) -> List[Bullet]:
        bullets = []
        self.t += 0.025
        if not self.in_pos:
            self.y += 3
            if self.y >= self.target_y:
                self.in_pos = True
        else:
            self.x += math.sin(self.t * 0.9) * self.speed * 2.5
            self.x  = clamp(self.x, 100, W - 100)
            self.y  = self.target_y + math.sin(self.t * 0.4) * 30

        self.rage = self.hp < self.max_hp * 0.3

        self.shoot_cd -= 1
        delay = 25 if not self.rage else 14
        if self.shoot_cd <= 0 and self.in_pos:
            self.shoot_cd = delay
            self.pattern  = (self.pattern + 1) % 4
            cx, cy = self.x, self.y

            if self.pattern == 0:   # Spread
                for i in range(9):
                    ang = math.pi/2 + (i-4) * 0.18
                    bullets.append(Bullet(cx, cy+40, ang, 6, 12,
                                          self.color, size=5, is_enemy=True))
            elif self.pattern == 1:  # Aimed burst
                base = angle_to((cx, cy), (px, py))
                for da in [-0.1, 0, 0.1]:
                    bullets.append(Bullet(cx, cy+40, base+da, 8, 15,
                                          RED, size=5, is_enemy=True))
            elif self.pattern == 2:  # Ring
                for i in range(12):
                    ang = i * math.pi / 6
                    bullets.append(Bullet(cx, cy, ang, 5, 10,
                                          ORANGE, size=4, is_enemy=True))
            elif self.pattern == 3:  # Spiral
                for i in range(6):
                    ang = self.t * 3 + i * math.pi / 3
                    bullets.append(Bullet(cx, cy, ang, 7, 12,
                                          MAGENTA, size=4, is_enemy=True))
        return bullets

    def take_damage(self, dmg):
        self.hp -= dmg
        if self.hp <= 0:
            self.hp    = 0
            self.alive = False

    def draw(self, surf):
        cx, cy = int(self.x), int(self.y)
        s = self.size
        col = self.color
        rage_pulse = abs(math.sin(self.t * 6)) if self.rage else 0

        # Outer glow
        glow_circle(surf, col, (cx, cy), s + 20 + int(rage_pulse*15), alpha=70)

        # Body segments
        for i, r in enumerate([s, s-14, s-28]):
            alpha_col = tuple(min(255, int(c * (0.3 + i*0.25))) for c in col)
            pygame.draw.circle(surf, alpha_col, (cx, cy), r)
            pygame.draw.circle(surf, col, (cx, cy), r, 2)

        # Rotating cannon arms
        for i in range(4):
            ang = self.t * 1.5 + i * math.pi / 2
            ex  = cx + math.cos(ang) * (s + 10)
            ey  = cy + math.sin(ang) * (s + 10)
            pygame.draw.line(surf, col, (cx, cy), (int(ex), int(ey)), 4)
            pygame.draw.circle(surf, WHITE, (int(ex), int(ey)), 7)
            glow_circle(surf, col, (int(ex), int(ey)), 14, alpha=80)

        # Eye
        eye_r = 20
        pygame.draw.circle(surf, DARK_GREY, (cx, cy), eye_r)
        pupil_x = cx + int(math.sin(self.t) * 8)
        pupil_y = cy + int(math.cos(self.t * 0.7) * 6)
        pygame.draw.circle(surf, col, (pupil_x, pupil_y), 10)
        pygame.draw.circle(surf, WHITE, (pupil_x, pupil_y), 4)
        if self.rage:
            pygame.draw.circle(surf, RED, (cx, cy), eye_r, 2)

        # HP bar
        pct = self.hp / self.max_hp
        draw_health_bar(surf, W//2 - 200, H - 50, 400, 16, pct, ORANGE, RED)
        lbl = F_HUD.render(self.name, True, col)
        surf.blit(lbl, (W//2 - lbl.get_width()//2, H - 76))

        pct_lbl = F_SMALL.render(f"{self.hp} / {self.max_hp}", True, WHITE)
        surf.blit(pct_lbl, (W//2 - pct_lbl.get_width()//2, H - 34))

    @property
    def rect(self):
        return pygame.Rect(self.x - self.size, self.y - self.size,
                           self.size*2, self.size*2)


# ─── EXPLOSION ────────────────────────────────────────────────────────────────
class Explosion:
    def __init__(self, x, y, color, size=1.0):
        self.x, self.y = x, y
        self.color  = color
        self.size   = size
        self.rings  = [(0, 1.0)]
        self.t      = 0
        self.max_t  = int(40 * size)
        self.alive  = True

    def update(self):
        self.t += 1
        self.rings = [(r + 4*self.size, a * 0.88) for r, a in self.rings]
        if self.t % 5 == 0 and self.t < self.max_t // 2:
            self.rings.append((0, 0.9))
        if all(a < 0.05 for _, a in self.rings):
            self.alive = False

    def draw(self, surf):
        for r, a in self.rings:
            if a < 0.05: continue
            col = tuple(int(c * a) for c in self.color)
            pygame.draw.circle(surf, col,
                                (int(self.x), int(self.y)), int(r), 3)


# ─── HUD ──────────────────────────────────────────────────────────────────────
class HUD:
    def __init__(self):
        self.score_anim = 0
        self.combo_t    = 0

    def draw(self, surf, player, score, wave, combo, fps, boss=None):
        # Top-left: HP + Shield
        draw_text(surf, "HULL", F_TINY, CYAN_DIM, 70, 22)
        draw_health_bar(surf, 14, 32, 200, 14,
                        player.hp / player.max_hp, CYAN, RED)
        hp_txt = F_TINY.render(f"{player.hp}/{player.max_hp}", True, WHITE)
        surf.blit(hp_txt, (220, 32))

        if player.shield > 0:
            draw_text(surf, "SHIELD", F_TINY, GREEN, 70, 52)
            draw_health_bar(surf, 14, 62, 200, 10,
                            min(1, player.shield / 100), GREEN, CYAN_DIM)

        # Top-right: Score + Wave
        score_txt = F_MED.render(f"SCORE  {score:,}", True, YELLOW)
        surf.blit(score_txt, (W - score_txt.get_width() - 16, 14))
        wave_txt = F_HUD.render(f"WAVE  {wave}", True, CYAN)
        surf.blit(wave_txt, (W - wave_txt.get_width() - 16, 44))

        # Combo
        if combo > 1:
            alpha = min(255, int(255 * (self.combo_t / 120)))
            col   = YELLOW if combo < 5 else ORANGE if combo < 10 else RED
            draw_text(surf, f"x{combo} COMBO!", F_LARGE, col,
                      W//2, 50, alpha)
        self.combo_t = max(0, self.combo_t - 1) if combo <= 1 else 120

        # Active power-ups
        pu_x = 14
        for label, timer, col in [
            ("TRIPLE", player.triple, CYAN),
            ("RAPID",  player.rapid,  YELLOW),
            ("LASER",  player.laser,  PURPLE),
        ]:
            if timer > 0:
                pct = timer / 300
                pygame.draw.rect(surf, DARK_GREY,  (pu_x, H-34, 80, 12), border_radius=4)
                pygame.draw.rect(surf, col, (pu_x, H-34, int(80*pct), 12), border_radius=4)
                lbl = F_TINY.render(label, True, col)
                surf.blit(lbl, (pu_x, H-52))
                pu_x += 92

        # Dash cooldown
        if player.dash_cd > 0:
            pct = 1 - player.dash_cd / 60
            draw_health_bar(surf, W//2-50, H-24, 100, 8, pct, CYAN, CYAN_DIM)
            dash_lbl = F_TINY.render("DASH", True, CYAN_DIM)
            surf.blit(dash_lbl, (W//2 - dash_lbl.get_width()//2, H-40))

        # FPS (corner)
        fps_txt = F_TINY.render(f"FPS {fps:.0f}", True, GREY)
        surf.blit(fps_txt, (W - 60, H - 20))


# ─── WAVE MANAGER ─────────────────────────────────────────────────────────────
class WaveManager:
    def __init__(self):
        self.wave        = 1
        self.enemies_spawned = 0
        self.enemies_total   = 0
        self.spawn_timer     = 0
        self.boss_wave   = False
        self.between     = False
        self.between_t   = 0
        self.boss: Optional[Boss] = None

    def start_wave(self, wave, enemies: List):
        self.wave   = wave
        self.between = False
        self.boss_wave = (wave % 5 == 0)
        if self.boss_wave:
            self.boss = Boss(wave)
            self.enemies_total = 0
        else:
            n = 6 + wave * 2
            self.enemies_total   = n
            self.enemies_spawned = 0
            self.spawn_timer     = 0
            kinds = ["scout"] * 5 + ["heavy"] * 2 + ["drone"] * 3 + ["sniper"] * 2
            self._queue = [random.choice(kinds) for _ in range(n)]

    def update(self, enemies: List, particles) -> bool:
        """Returns True when wave is complete."""
        if self.between:
            self.between_t -= 1
            return self.between_t <= 0

        if self.boss_wave:
            if self.boss and not self.boss.alive:
                self.boss = None
                self.between = True
                self.between_t = 180
                return False
            return False

        self.spawn_timer -= 1
        if (self.spawn_timer <= 0 and
                self.enemies_spawned < self.enemies_total):
            self.spawn_timer = max(20, 60 - self.wave * 3)
            kind = self._queue[self.enemies_spawned]
            enemies.append(Enemy(kind))
            self.enemies_spawned += 1

        if self.enemies_spawned >= self.enemies_total and not enemies:
            self.between = True
            self.between_t = 150
        return False


# ─── SCREENS ──────────────────────────────────────────────────────────────────
def draw_menu(surf, stars, t):
    surf.fill(DEEP_SPACE)
    stars.update(0.5)
    stars.draw(surf)

    # Nebula blobs
    for bx, by, br, col in [(300,200,180,BLUE),(750,500,150,PURPLE),(550,380,120,CYAN)]:
        glow_circle(surf, col, (bx, by), br, alpha=30)

    # Title
    shadow = F_TITLE.render("NEBULA ASSAULT", True, (0, 60, 120))
    surf.blit(shadow, (W//2 - shadow.get_width()//2 + 3, 163))
    title = F_TITLE.render("NEBULA ASSAULT", True, CYAN)
    surf.blit(title, (W//2 - title.get_width()//2, 160))

    subtitle = F_MED.render("AN ADVANCED SPACE SHOOTER", True, GREY)
    surf.blit(subtitle, (W//2 - subtitle.get_width()//2, 250))

    blink = (t // 30) % 2 == 0
    if blink:
        prompt = F_LARGE.render("PRESS  ENTER  TO  PLAY", True, YELLOW)
        surf.blit(prompt, (W//2 - prompt.get_width()//2, 380))

    controls = [
        ("WASD / ARROWS", "Move"),
        ("SPACE",         "Shoot"),
        ("SHIFT",         "Dash"),
        ("ESC",           "Pause"),
    ]
    for i, (key, action) in enumerate(controls):
        k = F_SMALL.render(key, True, CYAN)
        a = F_SMALL.render(f"—  {action}", True, GREY)
        x = W//2 - 120
        y = 480 + i * 34
        surf.blit(k, (x, y))
        surf.blit(a, (x + 160, y))


def draw_gameover(surf, stars, score, wave):
    surf.fill(DEEP_SPACE)
    stars.update(0.3)
    stars.draw(surf)
    glow_circle(surf, RED, (W//2, H//2 - 60), 200, alpha=50)
    draw_text(surf, "GAME OVER", F_TITLE, RED, W//2, H//2 - 80)
    draw_text(surf, f"SCORE:  {score:,}", F_LARGE, YELLOW, W//2, H//2 + 20)
    draw_text(surf, f"REACHED WAVE  {wave}", F_MED, CYAN, W//2, H//2 + 80)
    draw_text(surf, "PRESS  R  TO  RESTART     ESC  TO  QUIT",
              F_SMALL, GREY, W//2, H//2 + 140)


def draw_pause(surf):
    overlay = pygame.Surface((W, H), pygame.SRCALPHA)
    overlay.fill((0, 0, 0, 160))
    surf.blit(overlay, (0, 0))
    draw_text(surf, "PAUSED", F_TITLE, CYAN, W//2, H//2 - 60)
    draw_text(surf, "PRESS  ESC  TO  RESUME", F_MED, GREY, W//2, H//2 + 20)


# ─── SCREEN SHAKE ─────────────────────────────────────────────────────────────
class ScreenShake:
    def __init__(self):
        self.t = 0
        self.intensity = 0

    def shake(self, intensity=8, duration=12):
        self.intensity = max(self.intensity, intensity)
        self.t = max(self.t, duration)

    def get_offset(self):
        if self.t > 0:
            ox = random.randint(-self.intensity, self.intensity)
            oy = random.randint(-self.intensity, self.intensity)
            self.t -= 1
            self.intensity = max(0, self.intensity - 0.3)
            return ox, oy
        return 0, 0


# ─── MAIN GAME ────────────────────────────────────────────────────────────────
def run_game():
    stars    = StarField(300)
    player   = Player()
    particles= ParticleSystem()
    hud      = HUD()
    wm       = WaveManager()
    shaker   = ScreenShake()

    enemies:    List[Enemy]    = []
    p_bullets:  List[Bullet]   = []
    e_bullets:  List[Bullet]   = []
    explosions: List[Explosion]= []
    powerups:   List[PowerUp]  = []

    score    = 0
    combo    = 0
    combo_t  = 0
    wave     = 1

    wm.start_wave(wave, enemies)

    game_surf = pygame.Surface((W, H))

    running  = True
    paused   = False

    nuke_flash = 0
    wave_flash = 0

    while running:
        dt = clock.tick(FPS)
        fps = clock.get_fps()

        # ── EVENTS
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                return "quit"
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_ESCAPE:
                    paused = not paused
                if not paused:
                    if event.key == pygame.K_SPACE:
                        new_b = player.shoot()
                        p_bullets.extend(new_b)

        if paused:
            draw_pause(screen)
            pygame.display.flip()
            continue

        keys = pygame.key.get_pressed()

        # Continuous shooting
        if keys[pygame.K_SPACE]:
            p_bullets.extend(player.shoot())

        # ── PLAYER UPDATE
        player.handle_input(keys, particles)

        # ── BULLETS UPDATE
        for b in p_bullets: b.update()
        for b in e_bullets: b.update()
        p_bullets = [b for b in p_bullets if b.alive]
        e_bullets = [b for b in e_bullets if b.alive]

        # ── ENEMIES UPDATE
        for e in enemies:
            new_b = e.update(player.x, player.y)
            e_bullets.extend(new_b)
        enemies = [e for e in enemies if e.alive]

        # ── BOSS UPDATE
        if wm.boss:
            new_b = wm.boss.update(player.x, player.y)
            e_bullets.extend(new_b)

        # ── PARTICLES + EXPLOSIONS
        particles.update()
        for ex in explosions: ex.update()
        explosions = [ex for ex in explosions if ex.alive]

        # ── POWERUPS
        for pu in powerups: pu.update()
        powerups = [pu for pu in powerups if pu.alive]

        # ── COLLISIONS: player bullets vs enemies
        for b in p_bullets[:]:
            # vs enemies
            for e in enemies[:]:
                if dist((b.x, b.y), (e.x, e.y)) < e.size + b.size:
                    b.alive = False
                    particles.emit(b.x, b.y, b.color, n=6, speed=3, life=18, size=2)
                    if e.take_damage(b.dmg):
                        particles.explosion(e.x, e.y, e.color, ORANGE, n=35)
                        explosions.append(Explosion(e.x, e.y, e.color, 0.7))
                        shaker.shake(5, 8)
                        score += e.score * max(1, combo)
                        combo  += 1
                        combo_t = 120
                        if random.random() < 0.18:
                            kind = random.choice(list(POWERUP_TYPES.keys()))
                            powerups.append(PowerUp(e.x, e.y, kind))
                    break
            # vs boss
            if wm.boss and b.alive:
                if dist((b.x, b.y), (wm.boss.x, wm.boss.y)) < wm.boss.size + b.size:
                    b.alive = False
                    particles.emit(b.x, b.y, b.color, n=4, speed=3, life=15)
                    wm.boss.take_damage(b.dmg)
                    if not wm.boss.alive:
                        particles.explosion(wm.boss.x, wm.boss.y,
                                            wm.boss.color, YELLOW, n=80)
                        explosions.append(Explosion(wm.boss.x, wm.boss.y,
                                                    wm.boss.color, 2.5))
                        shaker.shake(16, 30)
                        score += 2000 * wave
                        combo += 5

        # ── COLLISIONS: enemy bullets vs player
        for b in e_bullets[:]:
            if dist((b.x, b.y), (player.x, player.y)) < 22:
                b.alive = False
                player.take_damage(b.dmg)
                particles.emit(player.x, player.y, RED, n=12, speed=4, life=20)
                shaker.shake(8, 10)
                combo = 0

        # Enemy body vs player
        for e in enemies:
            if dist((e.x, e.y), (player.x, player.y)) < e.size + 20:
                player.take_damage(15)
                e.alive = False
                shaker.shake(10, 12)
                particles.explosion(e.x, e.y, e.color, RED, n=25)

        # ── POWERUP COLLECT
        for pu in powerups[:]:
            if dist((pu.x, pu.y), (player.x, player.y)) < 36:
                pu.alive = False
                particles.emit(pu.x, pu.y, pu.color, n=20, speed=4, life=30)
                if pu.kind == "triple":  player.triple = 300
                elif pu.kind == "rapid": player.rapid  = 300
                elif pu.kind == "shield":player.shield = 100
                elif pu.kind == "laser": player.laser  = 300
                elif pu.kind == "health":
                    player.hp = min(player.max_hp, player.hp + 30)
                elif pu.kind == "nuke":
                    for e in enemies:
                        particles.explosion(e.x, e.y, e.color, YELLOW, n=20)
                        score += e.score
                    enemies.clear()
                    if wm.boss:
                        wm.boss.take_damage(200)
                    nuke_flash = 20
                    shaker.shake(20, 20)

        # ── COMBO TIMEOUT
        combo_t -= 1
        if combo_t <= 0:
            combo = 0

        # ── ENGINE TRAIL PARTICLES for player
        if (int(pygame.time.get_ticks() / 30)) % 2 == 0:
            for ox in [-10, 0, 10]:
                col = random.choice([CYAN, BLUE, (0, 160, 200)])
                particles.emit(
                    player.x + ox + random.uniform(-2, 2),
                    player.y + 22,
                    col, n=1, speed=2, direction=math.pi/2,
                    spread=0.5, life=20, size=2, gravity=0.08
                )

        # ── WAVE LOGIC
        if wm.update(enemies, particles):
            wave += 1
            wm.start_wave(wave, enemies)
            wave_flash = 120
            shaker.shake(6, 10)

        # ── DRAW ──────────────────────────────────────────────────────────────
        ox, oy = shaker.get_offset()

        game_surf.fill(DEEP_SPACE)

        # Background nebula
        for bx, by, br, col in [
            (200, 150, 200, BLUE),
            (800, 400, 180, PURPLE),
            (500, 600, 160, (0, 40, 80)),
        ]:
            glow_circle(game_surf, col, (bx, by), br, alpha=20)

        stars.update(0.8 + wave * 0.05)
        stars.draw(game_surf)

        # Explosions
        for ex in explosions: ex.draw(game_surf)

        # Particles
        particles.draw(game_surf)

        # Power-ups
        for pu in powerups: pu.draw(game_surf)

        # Enemies
        for e in enemies: e.draw(game_surf)

        # Boss
        if wm.boss: wm.boss.draw(game_surf)

        # Bullets
        for b in e_bullets: b.draw(game_surf)
        for b in p_bullets: b.draw(game_surf)

        # Player
        if player.alive:
            player.draw(game_surf)

        # Nuke flash
        if nuke_flash > 0:
            fl = pygame.Surface((W, H))
            fl.fill(YELLOW)
            fl.set_alpha(int(nuke_flash * 12))
            game_surf.blit(fl, (0, 0))
            nuke_flash -= 1

        # Wave announce
        if wave_flash > 0:
            alpha = min(255, wave_flash * 3)
            draw_text(game_surf, f"WAVE  {wave}", F_TITLE, CYAN,
                      W//2, H//2, alpha)
            if wm.boss_wave:
                draw_text(game_surf, "⚠  BOSS INCOMING  ⚠", F_LARGE, RED,
                          W//2, H//2 + 80, alpha)
            wave_flash -= 1

        # HUD
        hud.draw(game_surf, player, score, wave, combo, fps, wm.boss)

        # Grid overlay (subtle)
        for gx in range(0, W, 80):
            pygame.draw.line(game_surf, (15, 20, 35), (gx, 0), (gx, H))
        for gy in range(0, H, 80):
            pygame.draw.line(game_surf, (15, 20, 35), (0, gy), (W, gy))

        screen.blit(game_surf, (ox, oy))
        pygame.display.flip()

        if not player.alive:
            return ("gameover", score, wave)

    return "quit"


# ─── ENTRY POINT ──────────────────────────────────────────────────────────────
def main():
    stars = StarField(300)
    t     = 0
    state = "menu"
    score = 0
    wave  = 1

    while True:
        clock.tick(FPS)
        t += 1

        if state == "menu":
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    pygame.quit(); sys.exit()
                if event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_RETURN:
                        state = "game"
                    if event.key == pygame.K_ESCAPE:
                        pygame.quit(); sys.exit()
            draw_menu(screen, stars, t)
            pygame.display.flip()

        elif state == "game":
            result = run_game()
            if result == "quit":
                pygame.quit(); sys.exit()
            elif isinstance(result, tuple) and result[0] == "gameover":
                _, score, wave = result
                state = "gameover"

        elif state == "gameover":
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    pygame.quit(); sys.exit()
                if event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_r:
                        state = "game"
                    if event.key == pygame.K_ESCAPE:
                        pygame.quit(); sys.exit()
            draw_gameover(screen, stars, score, wave)
            pygame.display.flip()


if __name__ == "__main__":
    main()
