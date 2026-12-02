# The tfvars for this module contain personal emails, so they are not committed.
# The source of truth is a copy stored in the (versioned, KMS-encrypted) remote
# state bucket, which only project admins can read.
STATE_BUCKET := 7612a8-argoproj-bucket-tfstate
VARS_URI     := gs://$(STATE_BUCKET)/tf/user-access/vars/default.tfvars
VARS_FILE    := vars/default.tfvars
# Generation of the remote tfvars that VARS_FILE was pulled from.
GEN_FILE     := vars/.default.tfvars.generation
# Snapshot of VARS_FILE taken at plan time; this exact file is uploaded on apply.
PLANNED_VARS := vars/.default.tfvars.planned

.PHONY: login
login:
	gcloud auth login
	gcloud auth application-default login

# Download the current tfvars and remember its generation.
.PHONY: pull-vars
pull-vars:
	@gen=$$(gcloud storage objects describe $(VARS_URI) --format='value(generation)') && \
	gcloud storage cp "$(VARS_URI)#$$gen" $(VARS_FILE) && \
	echo $$gen > $(GEN_FILE) && \
	echo "Pulled $(VARS_URI) (generation $$gen)"

# One-time bootstrap: use the local tfvars as the first remote version.
.PHONY: init-vars
init-vars:
	@test -f $(VARS_FILE) || { echo "$(VARS_FILE) not found"; exit 1; }
	echo 0 > $(GEN_FILE)

# Fail if the remote tfvars changed since it was pulled.
.PHONY: check-generation
check-generation:
	@test -f $(GEN_FILE) || { echo "Run 'make pull-vars' first"; exit 1; }
	@expected=$$(cat $(GEN_FILE)); \
	if [ "$$expected" = "0" ]; then exit 0; fi; \
	current=$$(gcloud storage objects describe $(VARS_URI) --format='value(generation)') && \
	[ "$$current" = "$$expected" ] || { echo "Remote tfvars changed (generation $$expected -> $$current). Run 'make pull-vars', re-apply your edits and plan again."; exit 1; }

.PHONY: plan
plan: check-generation
	@test -f $(VARS_FILE) || { echo "$(VARS_FILE) not found, run 'make pull-vars' first"; exit 1; }
	cp $(VARS_FILE) $(PLANNED_VARS)
	@echo "--- Access changes compared to the remote tfvars:"
	@if [ "$$(cat $(GEN_FILE))" = "0" ]; then echo "(no remote tfvars yet)"; \
	else gcloud storage cat $(VARS_URI) | diff -u --label remote --label local - $(PLANNED_VARS) || true; fi
	tofu init -upgrade && tofu plan -var-file=$(PLANNED_VARS) -out default.tfplan

.PHONY: apply
apply: check-generation
	@test -f $(PLANNED_VARS) || { echo "Run 'make plan' first"; exit 1; }
	tofu apply default.tfplan
	gcloud storage cp --if-generation-match=$$(cat $(GEN_FILE)) $(PLANNED_VARS) $(VARS_URI)
	gcloud storage objects describe $(VARS_URI) --format='value(generation)' > $(GEN_FILE)
	rm -f $(PLANNED_VARS)
