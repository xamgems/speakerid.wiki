# API Specification

## new_speaker
* **Method**: `POST`
* **Params**: `string` name
* **Returns**: A unique `string` identifier for the specified user if that name has been 
successfully entered into the database.
* **URI**: */new_speaker*

## get_speakers
* **Method**: `GET`
* **Params**:
* **Returns**: A list of (`string` name, `string` user_id) pairs.
* **URI**: */get_speakers*

predict(wav) -> [(id, vote_count),, ...]

learn_speaker(wav, id) ->