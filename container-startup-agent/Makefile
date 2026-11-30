PROJECT=risd-media-webhook
ZONE_DOCKER=us-central1
ZONE_GCP=us-central1-a

REPO_NAME=risd-webhook-docker-repo

DOCKER_PROJECT=risd-webook-server
# update with package.json, this flows into gen-startup-script
DOCKER_VERSION=v4-0-2

ENV_PROD=.env.rackspace.prod-v3-0-9
ENV_STAGE=.env.risd.stage-v3-0-9

# change ALL 3 per deployment
# ENV_NAME : prod | stage, BRANCH, ENV=../$(ENV_STAGE | ENV_PROD)
ENV_NAME=stage
BRANCH=develop
ENV=../$(ENV_STAGE)

# stable
# DOCKER_NAME should match the startup-script CONTAINER_IMAGE
DOCKER_NAME_ACTIVE=risd-webhook-$(ENV_NAME)
DOCKER_NAME_TAGGED=$(DOCKER_NAME_ACTIVE):$(DOCKER_VERSION)
INSTANCE_NAME=instance--$(DOCKER_NAME_ACTIVE)--$(DOCKER_VERSION)
DOCKER_LABEL=risd-webhook=$(BRANCH)
STARTUP=startup-script-$(ENV_NAME).sh

build:
	docker buildx build --no-cache --tag $(DOCKER_NAME_ACTIVE) --build-arg BRANCH=$(BRANCH) --platform linux/amd64,linux/arm64 ../

# echo-test:
# 	echo $(shell ./bin/env-to-gcp-args $(ENV))

# Push image to Artifact Registry
# 1. One time: Create artifact in google
artifact-repo-create:
	gcloud artifacts repositories create $(REPO_NAME) \
		--repository-format=docker \
		--location=$(ZONE_DOCKER) \
		--description="risd-webhook-docker-repo" \
		--project=$(PROJECT)

# 2. verify it exists
artifact-repo-verify:
	gcloud artifacts repositories list \
		--project=$(PROJECT)

artifact-repo-describe:
	gcloud artifacts repositories describe $(REPO_NAME) \
		--location=$(ZONE_DOCKER) \
		--project=$(PROJECT)

# 3. Log in to docker
auth-docker:
	gcloud auth print-access-token | \
	  docker login \
		  -u oauth2accesstoken \
		  --password-stdin https://$(ZONE_DOCKER)-docker.pkg.dev
	gcloud auth configure-docker $(ZONE_DOCKER)-docker.pkg.dev

# 4. tag for artifact registry. 
tag-image:
	docker tag $(DOCKER_NAME_ACTIVE) \
		$(ZONE_DOCKER)-docker.pkg.dev/$(PROJECT)/$(REPO_NAME)/$(DOCKER_NAME_TAGGED)

# 5. push artifact registry name to to docker hub
docker-push-image:
	docker push $(ZONE_DOCKER)-docker.pkg.dev/$(PROJECT)/$(REPO_NAME)/$(DOCKER_NAME_TAGGED)

artifact-list-images:
	gcloud artifacts docker images list \
		$(ZONE_DOCKER)-docker.pkg.dev/$(PROJECT)/$(REPO_NAME) \
		--limit=5 \
		--include-tags

gen-startup-scripts:
	./bin/gen-startup-script $(ENV_NAME) $(DOCKER_VERSION)

instance-create: gen-startup-scripts
	gcloud compute instances create $(INSTANCE_NAME) \
		--zone=$(ZONE_GCP) \
		--image-family=cos-stable \
		--image-project=cos-cloud \
		--machine-type e2-medium \
		--boot-disk-size 40GB \
		--tags http-server,https-server \
		--metadata-from-file COS_ENV=$(ENV),startup-script="./$(STARTUP)"
	echo "Update cloudflare with this IP address"

instance-ssh:
	gcloud compute ssh $(INSTANCE_NAME) \
		--zone $(ZONE_GCP)

instance-delete:
	gcloud compute instances delete $(INSTANCE_NAME) \
		--zone=$(ZONE_GCP)

run:
	docker container run \
		--name risd-webhook-vm \
		--publish 80:80 \
		--env DEBUG=* \
		--env-file $(ENV) \
		--label $(DOCKER_LABEL) \
		$(DOCKER_NAME_ACTIVE)

run-dev:
	docker container run --rm \
		--name risd-webhook-vm \
		--publish 80:80 \
		--env DEBUG=* \
		--env-file $(ENV) \
		--label $(DOCKER_LABEL) \
		-v "$(dir $(shell pwd))":/home/webhook/webhook-server-open \
		-w /home/webhook/webhook-server-open \
		$(DOCKER_NAME_ACTIVE)

run-test:
	docker container run --rm \
		--name risd-webhook-vm \
		--publish 80:80 \
		--env DEBUG=* \
		--env TEST_ENV=$(ENV_NAME) \
		--env-file $(ENV) \
		--label $(DOCKER_LABEL) \
		-v "$(dir $(shell pwd))":/home/webhook/webhook-server-open \
		-v $$HOME/.risdmedia:/home/webhook/wh-config \
		-w /home/webhook/webhook-server-open \
		$(DOCKER_NAME_ACTIVE) \
		npm run test > test-run.txt

run-script:
	docker container run --rm -it \
		--name risd-webhook-vm \
		--env DEBUG=* \
		--env TEST_ENV=$(ENV_NAME) \
		--env-file $(ENV) \
		--label $(DOCKER_LABEL) \
		-v "$(dir $(shell pwd))":/home/webhook/webhook-server-open \
		-v $$HOME/.risdmedia:/home/webhook/wh-config \
		-w /home/webhook/webhook-server-open \
		$(DOCKER_NAME_ACTIVE) \
		npm install

# npm install
# npm test
# npm audit
# npx tape test/firebase/admin.js
# npx tape test/libs/cloudStorage.js
# npx tape test/libs/invite.js
# npx tape test/libs/server.js

prune:
	docker container prune --force --filter "label=$(DOCKER_LABEL)"

run-opencode:
	docker container run --rm -it \
		--name risd-webhook-vm-opencode \
		--publish 80:80 \
		--env DEBUG=* \
		--env TEST_ENV=$(ENV_NAME) \
		--env-file $(ENV) \
		--label $(DOCKER_LABEL) \
		-v "$(dir $(shell pwd))":/home/webhook/webhook-server-open \
		-v $$HOME/.risdmedia:/home/webhook/wh-config \
		-v $$HOME/.opencode:/home/webhook/.opencode \
		-w /home/webhook/webhook-server-open \
		$(DOCKER_NAME_ACTIVE) \
		npx opencode
