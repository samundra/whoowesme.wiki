Traefik dashboard page is available at [http://localhost:8080/](http://localhost:8080/). 

1. Open `Traefik dashbaord`
2. Under `HTTP` section. There is `Services` sub-section Click on `Explore` link on this sub-section.

![Http Services](https://user-images.githubusercontent.com/760855/97795928-dad6ea80-1c3e-11eb-95bf-701f5eca7143.png)

3. Click on `whobackend@docker` to see backend health service. After whobackend@docker page is opened, under `Servers` section it should have green check-mark. Green check-mark means it is functioning as expected. If this is red then it means either the service currently not available.

![List of available services](https://user-images.githubusercontent.com/760855/97795944-2e493880-1c3f-11eb-82cf-8a32e15f567e.png)

### Backend Service

![Backend Service](https://user-images.githubusercontent.com/760855/97795929-ed512400-1c3e-11eb-85e0-5668be45d456.png)

4. Click on `whofrontend@docker` to see frontend health service. After whofrontend@docker page is opened, under `Servers` section it should have green check-mark. Green check-mark means it is functioning as expected. If this is red then it means either the service currently not available.

### Frontend Service

![Frontend Service](https://user-images.githubusercontent.com/760855/97795936-00fc8a80-1c3f-11eb-82f0-022fde483e22.png)
