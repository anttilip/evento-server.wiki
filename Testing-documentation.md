## Backend
We used [rspec](http://rspec.info/) to test our application. Only thing we did not test was expiration of JSON Web Tokens used in authentication.
Backend coverage reports can be viewed [here](https://coveralls.io/github/anttilip/evento-server?branch=master).

To run tests locally:
1. `git clone https://github.com/anttilip/evento-server.git`
2. `cd evento-server/evento`
4. `bundle install`
5. `rspec spec`

## Frontend
We had a bit trouble in testing frontend, but finally managed to write clear, readable and extendable tests. We are using [Enzyme](https://github.com/airbnb/enzyme) to extend Facebook's own testing library Jest, [sinon](http://sinonjs.org/) for spies, mocks and stubs and finally [fetch-mock](http://www.wheresrhys.co.uk/fetch-mock/) to mock fetches in our API interface.

Frontend coverage reports can be viewed [here](https://coveralls.io/github/JaakkoLipsanen/evento?branch=master).

To run tests locally:
1. `git clone https://github.com/JaakkoLipsanen/evento.git`
2. `cd evento/evento`
3. `npm install`
4. `npm test`
