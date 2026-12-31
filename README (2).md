# Server Meltdown

A browser tower defense game where your towers are backend tools and the enemies are traffic. Survive 10 waves without your server going down.

## Towers

| Tower | Cost | What it does |
|---|---|---|
| Balancer | 60 | Processes up to 3 requests at once, any type |
| Cache | 50 | Instantly serves one read at a time |
| Limiter | 40 | Blocks one bot at a time |

## Traffic

- **Reads** (green): balancers or caches handle them.
- **Writes** (orange): only balancers handle them. Each one that gets through costs 10% uptime.
- **Bots** (red): fast. Balancers or limiters handle them.

Reads and bots that get through cost 6% uptime.

## How to play

1. Choose a tower and tap an empty square off the path.
2. Press **Start wave**.
3. Earn credits from handled requests and cleared waves.
4. Tap a tower to upgrade it (up to level 3).

## Run it

Download `server-meltdown.html` and open it in a modern browser. No install or build step.

## Built with

HTML, CSS, vanilla JavaScript and Canvas.

## Limitations

This is an early, simplified model. The balancer acts like a turret and does not yet distribute traffic across servers.

## Roadmap

- [ ] Multiple servers with real load balancing
- [ ] Cache misses
- [ ] Database and message queue
- [ ] Autoscaling
