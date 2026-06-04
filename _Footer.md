import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

# Braiding Machine Parameters
NUM_CARRIERS = 8
RADIUS = 10
SPEED = 0.05

# Create figure
fig, ax = plt.subplots(figsize=(6, 6))
ax.set_xlim(-12, 12)
ax.set_ylim(-12, 12)
ax.set_aspect('equal')
ax.set_title("Virtual Braiding Machine Simulation")

# Draw carrier path
circle = plt.Circle((0, 0), RADIUS, fill=False, linestyle='--')
ax.add_patch(circle)

# Carrier points
carriers, = ax.plot([], [], 'o', markersize=8)

def update(frame):
    angles = np.linspace(
        0, 2 * np.pi,
        NUM_CARRIERS,
        endpoint=False
    )

    # Alternate rotation directions
    for i in range(NUM_CARRIERS):
        if i % 2 == 0:
            angles[i] += frame * SPEED
        else:
            angles[i] -= frame * SPEED

    x = RADIUS * np.cos(angles)
    y = RADIUS * np.sin(angles)

    carriers.set_data(x, y)
    return carriers,

animation = FuncAnimation(
    fig,
    update,
    frames=500,
    interval=50,
    blit=True
)

plt.show()