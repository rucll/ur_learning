# To-do list

## Folder organization for `main` branch **$\leftarrow$ PRIORITY (Ishan)**

- .py file for dependency locations $\to$ `utility` folder
- Move GUI into top folder
  - Ideal structure: `si2dla_gui.py`, `si2dla.py`, `dataset_generator`, and at least one dataset in top-level
  - `si2dla.py` should be a renamed copy of `si2dla_new.py`
  - Dependencies for `si2dla_gui.py`:
    - rename `dom_inf_si2dla_gui` to `gui_helper`
    - within `gui_helper`:
      - `domain_inference.py` $\to$ `domain_inference/domain_inference.py` (new folder) ...
      - `k_tssi.py` $\to$ `domain_inference/k_tssi.py`
- Datasets in `data` folder should all be `.csv`
- `README` should be updated with a 'Get Started' section that includes:
  - Clear instructions on how to get started
  - Limitations of learner
  - Contact info for Adam to collect bugs/issues/requests etc. 

## Documentation

### Update documenation to reflect new file structure

### Readme for every folder
- Explanation of each file

### Installation instructions
- This could be as simple as running `pip install -r requirements.txt`
- If this doesn't work:
  - Installing `pip`  
  - Installing `graphviz`
  - Installing `graphviz` Python library


## Features to add

### Dataset generator
- Adding morphotactic restrictions 
- natural classes (might or might not be important)
- test more edge cases (all empty, only filled contexts, blank contexts with filled target and output) 
- The program should provide feedback to the user about a bad input (e.g. Left context "a #" is a bad input)
- potentially offer 2 output methods, one brings up a textbox that you can see immediately and one produces a download like we currently have (Ezra disagrees with this, but it was requested)

### si2dla_gui
- Delete commented code in main branch version
- Domain inference should be toggle-able
- Initial state, state outputs, (final states?,) needs to be marked **$\leftarrow$ PRIORITY (Divy)**
- Should be able to save results


## Vibecode a Javascript version to run on a website

## Bugs

### Dataset generator

- si2dla_gui crashes (or has crashed at least once) when run on data output by dataset generator

### si2dla_gui
- Doesn't clear old machines when loading new dataset 
  - Replace this with behavior where each run opens a new window **$\leftarrow$ PRIORITY (Arush)**
- Breaks on `Yagba_Nasalharmony.csv` -- throws error. This is probably because the data is formatted incorrectly. This should be replaced with a dialog box that says "Data could not be parsed, check data format." **$\leftarrow$ PRIORITY (Akhil)** 



