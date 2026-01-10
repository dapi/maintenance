# Maintenance Page Makefile
# Сборка и деплой Docker образа для maintenance page

REGISTRY := ghcr.io
ORG := dapi
IMAGE_NAME := maintenance-page
VERSION ?= latest

# Контакты поддержки (можно переопределить при вызове make)
SUPPORT_EMAIL ?= support@kiiiosk.store
SUPPORT_TELEGRAM ?= https://t.me/kiiiosk_support_ru

# Полное имя образа
IMAGE := $(REGISTRY)/$(ORG)/$(IMAGE_NAME)
IMAGE_TAG := $(IMAGE):$(VERSION)

# Docker build args
DOCKER_BUILD_ARGS := --platform linux/amd64
DOCKER_BUILD_ARGS += --build-arg SUPPORT_EMAIL=$(SUPPORT_EMAIL)
DOCKER_BUILD_ARGS += --build-arg SUPPORT_TELEGRAM=$(SUPPORT_TELEGRAM)

.PHONY: help
help: ## Показать эту справку
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-20s\033[0m %s\n", $$1, $$2}'

.PHONY: build
build: ## Собрать Docker образ
	@echo "Building $(IMAGE_TAG)..."
	docker build $(DOCKER_BUILD_ARGS) -t $(IMAGE_TAG) .
	@echo "✓ Built $(IMAGE_TAG)"

.PHONY: build-latest
build-latest: VERSION=latest
build-latest: build ## Собрать образ с тегом latest

.PHONY: build-version
build-version: ## Собрать образ с версией (использовать: make build-version VERSION=1.0.0)
	@if [ "$(VERSION)" = "latest" ]; then \
		echo "ERROR: Укажите VERSION (например: make build-version VERSION=1.0.0)"; \
		exit 1; \
	fi
	$(MAKE) build VERSION=$(VERSION)

.PHONY: tag-latest
tag-latest: ## Добавить тег latest к текущей версии
	@if [ "$(VERSION)" = "latest" ]; then \
		echo "ERROR: Укажите VERSION для таггирования"; \
		exit 1; \
	fi
	docker tag $(IMAGE):$(VERSION) $(IMAGE):latest
	@echo "✓ Tagged $(IMAGE):$(VERSION) as latest"

.PHONY: push
push: ## Запушить образ в registry
	@echo "Pushing $(IMAGE_TAG)..."
	docker push $(IMAGE_TAG)
	@echo "✓ Pushed $(IMAGE_TAG)"

.PHONY: push-latest
push-latest: VERSION=latest
push-latest: push ## Запушить образ с тегом latest

.PHONY: push-version
push-version: ## Запушить образ с версией (использовать: make push-version VERSION=1.0.0)
	@if [ "$(VERSION)" = "latest" ]; then \
		echo "ERROR: Укажите VERSION (например: make push-version VERSION=1.0.0)"; \
		exit 1; \
	fi
	$(MAKE) push VERSION=$(VERSION)

.PHONY: build-push
build-push: build push ## Собрать и запушить образ

.PHONY: release
release: ## Создать релиз (build + tag + push). Использовать: make release VERSION=1.0.0
	@if [ "$(VERSION)" = "latest" ]; then \
		echo "ERROR: Укажите VERSION для релиза (например: make release VERSION=1.0.0)"; \
		exit 1; \
	fi
	@echo "Creating release $(VERSION)..."
	$(MAKE) build VERSION=$(VERSION)
	$(MAKE) tag-latest VERSION=$(VERSION)
	$(MAKE) push VERSION=$(VERSION)
	$(MAKE) push-latest
	@echo "✓ Released version $(VERSION)"

.PHONY: test
test: ## Запустить контейнер локально для тестирования
	@echo "Starting test container on http://localhost:28080..."
	docker run -d --name maintenance-test -p 28080:8080 $(IMAGE_TAG)
	@echo "✓ Container started. Open http://localhost:28080"
	@echo "  Stop with: make test-stop"

.PHONY: test-stop
test-stop: ## Остановить тестовый контейнер
	@docker stop maintenance-test 2>/dev/null || true
	@docker rm maintenance-test 2>/dev/null || true
	@echo "✓ Test container stopped"

.PHONY: clean
clean: test-stop ## Удалить локальные образы
	@docker rmi $(IMAGE_TAG) 2>/dev/null || true
	@echo "✓ Cleaned up"

.PHONY: login
login: ## Залогиниться в GHCR (требует GITHUB_TOKEN)
	@if [ -z "$$GITHUB_TOKEN" ]; then \
		echo "ERROR: GITHUB_TOKEN не установлен"; \
		exit 1; \
	fi
	@echo $$GITHUB_TOKEN | docker login $(REGISTRY) -u $(shell git config user.name) --password-stdin
	@echo "✓ Logged in to $(REGISTRY)"

.PHONY: info
info: ## Показать информацию о конфигурации
	@echo "Registry:  $(REGISTRY)"
	@echo "Org:       $(ORG)"
	@echo "Image:     $(IMAGE_NAME)"
	@echo "Version:   $(VERSION)"
	@echo "Full tag:  $(IMAGE_TAG)"
	@echo ""
	@echo "Контакты поддержки:"
	@echo "  Email:    $(SUPPORT_EMAIL)"
	@echo "  Telegram: $(SUPPORT_TELEGRAM)"
