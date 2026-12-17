https://ollama.com/library/gemma4

# need to install [lm_studio](lm_studio_notes.md)
    lms get google/gemma-4-e4b


    lms server start --port 1234
    lms ls
    lms unload all 
    lms unload google/gemma-4-e4b
    lms load google/gemma-4-e4b --context-length 40960