# Services are listed explicitly, in startup order -- order matters:
# hindsight verifies its LLM and embedding connections at startup, so it
# must come up after model and embedding. New services must be added to
# both lists by hand (down is the reverse of up).
SERVICES := embedding model vision whisper search kyutai hindsight tools
DOWN_SERVICES := tools hindsight kyutai search whisper vision model embedding

up:
	@for d in $(SERVICES); do \
		echo "Starting $$d..."; \
		(cd $$d && docker compose up -d); \
	done

down:
	@for d in $(DOWN_SERVICES); do \
		echo "Stopping $$d..."; \
		(cd $$d && docker compose down); \
	done
