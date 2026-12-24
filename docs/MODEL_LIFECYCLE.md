# MODEL_LIFECYCLE.md
# Model Lifecycle: Load → Use → Unload

## 1. STORAGE (Idle State)
All specialist `.gguf` files sit safely on the device’s storage.
While idle:
- ✅ They consume **zero RAM**
- ✅ They consume **zero battery**
- ✅ They simply take up disk space

## 2. LOAD
When the user selects a specific task, the app first fully unloads any currently active model, then loads the required specialist from storage into RAM.

## 3. USE
The specialist runs locally, performs its dedicated task, and returns its proposal.

## 4. EDENCORE VALIDATION
Before anything is ever shown to the user, the Edencore safety layer validates the model’s output.

## 5. UNLOAD
Once the task is finished, the specialist is completely unloaded from RAM, freeing all memory.
The `.gguf` file remains safely stored on disk for next time.
