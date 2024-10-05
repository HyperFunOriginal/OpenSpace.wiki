# Hello World
Welcome to the OpenSpace wiki!

OpenSpace uses a dense grid to spatially partition particles. Information about the mass and distribution of particles are then averaged onto this grid and its mipmaps. Finally, a Barnes-Hut-like algorithm computes gravitational forces between cells, and a naive loop between particles within their cells. OpenSpace uses the standard Smoothed Particle Hydrodynamics approach to simulating astrophysical fluid dynamics. See [wikipedia's article on SPH](https://en.wikipedia.org/wiki/Smoothed-particle_hydrodynamics) for more information.