To run ELEVANT without using docker, follow the *RUN* commands in the [Dockerfile](https://github.com/ad-freiburg/elevant/tree/master/Dockerfile) up until

    RUN python3 -m spacy download en_core_web_sm

Then set the `DATA_DIR` variable in the Makefile to the directory in which you want to store the ELEVANT data files.

In `src/elevant/settings.py` add your data directory to the `_DATA_DIRECTORIES` list.

Finally, run

    export PYTHONPATH=$PYTHONPATH:src

to add ELEVANT's `src` directory to your python path in your current shell or add this command to your `.bashrc` file,
to add it permanently.