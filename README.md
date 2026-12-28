# piki-scoreboard

Piki is a web application for managing the results of competitions following the [World
Climbing](https://www.worldclimbing.com/) competition format. The logic deciding rankings may be out
of date from the latest World Climbing rules; the ranking logic was last updated December 2022.

For more information, see [`app/ui/help.html`](app/ui/help.html).

## Installing and Testing

Piki is developed and tested only for use with the Google Chrome web
browser. Piki may or may not work with other web browsers. Piki is
built using the [koru](https://github.com/jacott/koru) web application
framework.

Server Dependencies:

* Unix-like
* [Node.js](https://nodejs.org/en/) v18.7.0 or above
* [PostgreSQL](http://www.postgresql.org) v14 or above

Check out the project:

```sh
sudo -u postgres createuser -drs $USER
npm install
createdb pikidemo
./scripts/reset-test
```

To Demo the system:

```sh
./scripts/start-dev demo
```

Open [localhost:3000](http://localost:3000/)

Use email `su@example.com` and password `changeme` to sign in.


To run the tests:

```sh
npm t
```

## License

[GNU Affero General Public License v3.0](http://www.gnu.org/licenses/agpl.txt)

Copyright (c) 2015-2022 Geoff Jacobsen <geoffjacobsen@gmail.com>
