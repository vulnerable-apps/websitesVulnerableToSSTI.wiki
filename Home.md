Welcome to the websitesVulnerableToSSTI wiki!

I'm baking these containers and pushing them to the insecureapps DockerHub so we can spin them up easily within Docker compose without having to rebuild.

Image names:

```
insecureapps/vuln-ssti-go:latest
insecureapps/vuln-ssti-index:latest
insecureapps/vuln-ssti-java:latest
insecureapps/vuln-ssti-javascript:latest
insecureapps/vuln-ssti-php:latest
insecureapps/vuln-ssti-python-django:latest
insecureapps/vuln-ssti-python-flask-based:latest
insecureapps/vuln-ssti-python-tornado:latest
insecureapps/vuln-ssti-ruby:latest
```

Build commands:

```
export DOCKER_DEFAULT_PLATFORM=linux/amd64

docker build -t insecureapps/vuln-ssti-go:latest ./go/goTemplate/
docker build -t insecureapps/vuln-ssti-index:latest ./index/
docker build -t  insecureapps/vuln-ssti-java:latest ./java/springBased/
docker build -t insecureapps/vuln-ssti-javascript:latest ./javascript/
docker build -t insecureapps/vuln-ssti-php:latest ./php/
docker build -t insecureapps/vuln-ssti-python-django:latest ./python/python-django/
docker build -t insecureapps/vuln-ssti-python-flask-based:latest ./python/flaskBasedTests/
docker build -t insecureapps/vuln-ssti-python-tornado:latest ./python/python-Tornado/
docker build -t insecureapps/vuln-ssti-ruby:latest ./ruby/
```

Push commands:

```bash
docker push insecureapps/vuln-ssti-go:latest
docker push insecureapps/vuln-ssti-index:latest
docker push insecureapps/vuln-ssti-java:latest
docker push insecureapps/vuln-ssti-javascript:latest
docker push insecureapps/vuln-ssti-php:latest
docker push insecureapps/vuln-ssti-python-django:latest
docker push insecureapps/vuln-ssti-python-flask-based:latest
docker push insecureapps/vuln-ssti-python-tornado:latest
docker push insecureapps/vuln-ssti-ruby:latest
```

Docker compose file:

```yaml
services:
  index:
    image: insecureapps/vuln-ssti-index:latest
    ports:
     - "4000:4000"
  go:
    image: insecureapps/vuln-ssti-go:latest
  java:
    image: insecureapps/vuln-ssti-java:latest
  python-flask-based:
    image: insecureapps/vuln-ssti-python-flask-based:latest
  python-tornado:
    image: insecureapps/vuln-ssti-python-tornado:latest
  python-django:
    image: insecureapps/vuln-ssti-python-django:latest
  javascript:
    image: insecureapps/vuln-ssti-javascript:latest
  php:
    image: insecureapps/vuln-ssti-php:latest
  ruby:
    image: insecureapps/vuln-ssti-ruby:latest
```