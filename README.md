# Jovan Veljanoski

I’m a full-stack software engineer based in Ohrid, North Macedonia. I build web and mobile apps with TypeScript, React, React Native and NestJS.

I like working on problems where the software has to keep up with a change of plans. What happens when a driver loses signal halfway through a delivery? When should a car need its next service if the last one was early?

## [Roadvant](https://github.com/JokelinoDevelop/roadvant-portfolio) · Freight dispatch and tracking

I built a dispatch board for brokers and a mobile app for drivers. They share a typed API backed by PostgreSQL and PostGIS.

The driver app queues location updates in SQLite when connectivity drops. When it reconnects, it sends pending tracking stops first so a driver can end a session without waiting for every location point to upload.

[Architecture diagrams](https://github.com/JokelinoDevelop/roadvant-portfolio/blob/main/docs/engineering/architecture.md) · [Mobile sync tests](https://github.com/JokelinoDevelop/roadvant-portfolio/blob/main/apps/mobile/src/features/driver/tracking/tracking-sync.test.ts)

## [LifeStash](https://github.com/JokelinoDevelop/life-stash) · Household dashboard

I built a React PWA that brings vehicle maintenance, invoices and fitness into one daily view. A Hono API runs on Cloudflare Workers with D1 for storage.

A service reminder can depend on time or mileage, whichever comes first. Once the work is done, the next interval starts from the actual service date and odometer reading.

[Reminder logic](https://github.com/JokelinoDevelop/life-stash/blob/main/src/shared/domain/reminders.ts) · [Boundary cases](https://github.com/JokelinoDevelop/life-stash/blob/main/src/shared/domain/reminders.test.ts)

[Connect with me on LinkedIn](https://www.linkedin.com/in/jovan-veljanoski-6b7310211/)
