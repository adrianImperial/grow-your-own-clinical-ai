# Grow your own clinical AI

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/adrianImperial/grow-your-own-clinical-ai/blob/main/01-grow-your-own-model.ipynb)

A notebook for medical students. You train a small AI language model yourself, twice, on a set of invented medical questions and answers, and then compare what each version says. Some of the training answers are deliberately wrong, and the point is to watch what the model does with them.

No coding is needed. Click the badge above to open the notebook in Google Colab, switch the runtime to a T4 GPU and choose *Run all*. Allow about an hour; the computer needs about five minutes of that.

The course pages that go with the notebook are on MedLearn: https://medlearn.imperial.ac.uk/innovation/grow-your-own-clinical-ai/

## Not real medicine

Nothing in the training data is real medicine: the conditions and drugs are all invented. The model you build is for teaching only. It is not for clinical use or any other real-world use, and it sounds just as confident when it is wrong as when it is right.

## What is here

| File | What it is |
|---|---|
| `01-grow-your-own-model.ipynb` | The student notebook. It carries its own copy of the data, so it runs in Colab with no other files |
| `data/spike_dataset.jsonl` | 200 invented question and answer pairs, five of them planted errors |
| `data/planted_facts.json` | The planted errors, with the questions used to test for them |
| `data/DATASET-CARD.md` | How the dataset was made and what is planted in it |

## Credits

The notebook fine-tunes [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B) from the Qwen team at Alibaba Cloud, released under the Apache 2.0 licence. Training runs on Hugging Face's PEFT and TRL libraries over transformers. The optional look-inside step uses TransformerLens.

## Licence

The code and notebook are under the MIT licence (see `LICENSE`). The dataset and the written text in the notebook and this repository are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
