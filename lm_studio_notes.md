Install:
    Mac:
        brew install --cask lm-studio
        cd ~/.lmstudio/bin && ls

# Help
    lms help

# List the models available on disk
    lms ls

# List the models currently loaded in memory
    lms ps

# Unload a model
    lms unload google/gemma-4-e4b 

# Load a model
    lms load google/gemma-4-e4b --context-length 40524
    lms load google/gemma-4-e4b --context-length 131072
