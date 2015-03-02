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

## learn_speaker
* **Method**: `POST`
* **Params**: `string` id, `file` wav_sample
* **Returns**:
* **URI**: */learn_speaker*

## predict
* **Method**: `POST`
* **Params**: `file` wav_sample
* **Returns**: A list of (`string` id, `int` vote_count) pairs.
* **URI**: */predict*