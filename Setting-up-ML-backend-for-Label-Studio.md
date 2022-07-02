## Table of contents

1. [Links](#links)
2. [Requirements](#requirements)
3. [Deploying an example backend](#deploying-an-example-backend)
4. [Detectron2 example](#detectron2-example)

## Links

- [labelstud.io](https://labelstud.io/)
- [label-studio-ml-backend](https://github.com/heartexlabs/label-studio-ml-backend)
- [ML guide](https://labelstud.io/guide/ml.html)
- [GPT tutorial](https://labelstud.io/tutorials/gpt.html)
- [Quick start](https://labelstud.io/guide/index.html#Quick-start)

## Requirements

A prerequirement for setting up a ML backend for Label Studio is
[Docker Compose](https://docs.docker.com/compose/install/),
which in turn requires
[Docker Engine](https://docs.docker.com/engine/install/#server).

- Specifically [Quickstart with an example ML backend](https://labelstud.io/guide/ml.html#Quickstart-with-an-example-ML-backend)
  guides you to set up Compose.

See [Installing Docker Compose](Installing-Docker-Compose)
and [Installing Docker Engine](Installing-Docker-Engine)

(Thankfully the standard way to install Engine also installs Compose)

## Deploying an example backend

To set up the example used in the repo's docs, run the following

```sh
git clone https://github.com/heartexlabs/label-studio-ml-backend
cd label-studio-ml-backend/label_studio_ml/examples/simple_text_classifier
docker compose up
```

> If you installed via a different route you may have `docker-compose` as the command instead

Here's the project structure:

```sh
label-studio-ml-backend/label_studio_ml/examples/simple_text_classifier $ tree .
```
⇣
```
.
├── data
│   ├── redis
│   └── server
│       └── models
├── docker-compose.yml
├── Dockerfile
├── logs
├── README.md
├── requirements.txt
├── simple_text_classifier.py
└── _wsgi.py

5 directories, 6 files
```

There's a `data` directory with a subdirectory for each of the services, `redis` and `server`
(with a subdirectory `models`), and a `logs` directory.

- In fact these are all created when the service starts: notice they're not checked into the repo

The `docker-compose.yml` [Compose specification](https://docs.docker.com/compose/compose-file/)
file specifies the service names and where to mount these directories,
and the port number for the `server` service:

- The `redis` service:
  - mounts `./data/redis` as `/data`
  - also names its container and hostname `redis`
- The `server` service:
  - mounts `./data/server` as `/data`
  - mounts `./logs` as `/tmp`
  - sets environment variables including `MODEL_DIR` as `/data/models` and an API key
  - [defines a network link](https://docs.docker.com/compose/compose-file/#links) to the container
    in the `redis` service, thereby determining the order of service startup.
  - specifies that it `depends_on` the `redis` service, again determining order of service startup
    and shutdown.


```yml
version: "3.8"

services:
  redis:
    image: redis:alpine
    container_name: redis
    hostname: redis
    volumes:
      - "./data/redis:/data"
    expose:
      - 6379
  server:
    container_name: server
    build: .
    environment:
      - MODEL_DIR=/data/models
      - RQ_QUEUE_NAME=default
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - LABEL_STUDIO_ML_BACKEND_V2=true
      - LABEL_STUDIO_HOSTNAME=http://localhost:8000
      - LABEL_STUDIO_API_KEY=d6f8a2622d39e9d89ff0dfef1a80ad877f4ee9e3
    ports:
      - "9090:9090"
    depends_on:
      - redis
    links:
      - redis
    volumes:
      - "./data/server:/data"
      - "./logs:/tmp"
```

- The `LABEL_STUDIO_API_KEY` is specific to this backend
  (see [grep.app](https://grep.app/search?q=LABEL_STUDIO_API_KEY%3Dd6f8a2622d39e9d89ff0dfef1a80ad877f4ee9e3))
- The YAML specifies 2 services:
  - one named `redis` (which is spun up from the `redis:alpine` image and binds the `./data/redis`)
  - one named `server` (which depends on the one named `redis`)

The
[README](https://github.com/heartexlabs/label-studio-ml-backend/tree/master/label_studio_ml/examples/simple_text_classifier)
for this backend says to run `curl http://localhost:9090/health` to check the service is running OK,
and indeed it returns some JSON:

```json
{"model_dir":"/data/models","status":"UP","v2":"true"}
```

I don't want a text classifier like this though, I want a bounding box predictor (object detection model).
This one doesn't tick all the boxes for my needs, which are:

- [x] A HuggingFace model (the text classifier indeed uses HuggingFace `transformers.AutoTokenizer` and
  `transformers.AutoModelForCausalLM`).
- [ ] An image model (obviously it's not so far off: both types of model use a `tokenizer`/`processor` and a `model`)

If we hop into the examples directory and search for the `transformers` import statement we can see
what's been demo'd:

```sh
grep -r --include \*.py transformers
```
⇣
```
huggingface/gpt.py:from transformers import AutoTokenizer, AutoModelForCausalLM
bert/bert_classifier.py:from transformers import BertTokenizer, BertForSequenceClassification
bert/bert_classifier.py:from transformers import AdamW, get_linear_schedule_with_warmup
ner/ner.py:from transformers import (
ner/ner.py:from transformers import AdamW, get_linear_schedule_with_warmup
electra/electra.py:from transformers import ElectraTokenizerFast, ElectraForSequenceClassification
electra/electra.py:from transformers import Trainer
electra/electra.py:from transformers import TrainingArguments
```

So that's GPT, BERT, and Electra, all (text) language models. The `ner` directory likewise obviously
contains language models (for named entity recognition: BERT, Roberta, DistilBert, CamemBert).

## Detectron2 example

I searched for the name of the base class `LabelStudioMLBase` on the code search site grep.app
([here](https://grep.app/search?q=labelstudiomlbase)) and indeed I landed on an image model,
_Detectron2_, a well-known semantic segmentation model (which is closer to object detection with
bboxes, but I expect will be outputting pixel-level masks).

After some further digging, this turned out to be one of the
[LayoutParser](https://github.com/Layout-Parser/layout-parser)
developers'
[personal copy](https://github.com/lolipopshock/Detectron2_AL/blob/master/annotating/backend_model.py)
of code that would go on to become part of the official LayoutParser
[annotation service](https://github.com/Layout-Parser/annotation-service/blob/master/modeling/tools/model.py).

This is much closer to what I am aiming for, in fact it's the exact same task even,
however I want to use the LayoutLMv3 model on HuggingFace whereas this example
(obviously) is using a `layoutparser` model
(specifically `lp.Detectron2LayoutModel`)

From this example however, it's clear what function signatures we should aim for in an object
detection API:

```py
class ObjectDetectionAPI(LabelStudioMLBase):
    def __init__(self, freeze_extractor=False, **kwargs):
        ...

    def predict(self, tasks, **kwargs):
        image_urls = [task["data"][self.value] for task in tasks]
        images = [load_image_from_url(url) for url in image_urls]
        layouts = [self.model.detect(image) for image in images]
        predictions = []
        for image, layout in zip(images, layouts):
            height, width = image.shape[:2]
            result = [
                {
                    "from_name": self.from_name,
                    "to_name": self.to_name,
                    "original_height": height,
                    "original_width": width,
                    "source": "$image",
                    "type": "rectanglelabels",
                    "value": convert_block_to_value(block, height, width),
                }
                for block in layout
            ]
            predictions.append({"result": result})
        return predictions

    def fit(self, completions, workdir=None, batch_size=32, num_epochs=10, **kwargs):
        image_urls, image_classes = [], []
        print("Collecting completions...")
        # for completion in completions:
        #     if is_skipped(completion):
        #         continue
        #     image_urls.append(completion['data'][self.value])
        #     image_classes.append(get_choice(completion))
        print("Creating dataset...")
        # dataset = ImageClassifierDataset(image_urls, image_classes)
        # dataloader = DataLoader(dataset, shuffle=True, batch_size=batch_size)
        print("Train model...")
        # self.reset_model()
        # self.model.train(dataloader, num_epochs=num_epochs)
        print("Save model...")
        # model_path = os.path.join(workdir, 'model.pt')
        # self.model.save(model_path)
        return {"model_path": None, "classes": None}
```

Also note here that `convert_block_to_value(block, image_height, image_width)` returns:

```py
{
    "height": block.height / image_height * 100,
    "rectanglelabels": [str(block.type)],
    "rotation": 0,
    "width": block.width / image_width * 100,
    "x": block.coordinates[0] / image_width * 100,
    "y": block.coordinates[1] / image_height * 100,
    "score": block.score,
}
```

...and `block` is a single object from `layouts`, which is a list returned from
`self.model.detect(image)` where as already stated, the model is `Detectron2LayoutModel`
from `layoutparser` (source [here](https://github.com/Layout-Parser/layout-parser/blob/89aca0320acbeb8348369dba060bd1c892fbd50f/src/layoutparser/models/detectron2/layoutmodel.py#L33)).

If we [keep digging](https://github.com/Layout-Parser/layout-parser/blob/89aca0320acbeb8348369dba060bd1c892fbd50f/src/layoutparser/models/detectron2/layoutmodel.py#L124-L159),
we see the `detect` method returns what it gets from running the `gather_output`
method on the output of calling `self.model`. To disregard the model here, the "gathering" involves
creating `Layout` objects
([from the `lp.elements.layout` module](https://github.com/Layout-Parser/layout-parser/blob/main/src/layoutparser/elements/layout.py))
and putting [`TextBlock` objects](https://github.com/Layout-Parser/layout-parser/blob/main/src/layoutparser/elements/layout_elements.py#L1173)
in them, each populated with a `block` argument made of a
[`Rectangle`](https://github.com/Layout-Parser/layout-parser/blob/main/src/layoutparser/elements/layout_elements.py#L467),
both from the `lp.elements.layout_elements` module.

The `Rectangle` is a "manual dataclass" made of `x_1`, `y_1`, `x_2`, `y_2`
(or 'Lord of the Rings Bilbo' notation as I remember it: LT,RB).

So that's what a `block` is being iterated over in the `predict` method of
the `ObjectDetectionAPI` class which is subclassing `LabelStudioMLBase`,
and therefore we can interpret the values... The "x", and "y" are the
bbox left and top coordinate's percentages of the image width and height,
while the "height" and "width" of the bbox are again relative to the image's
height and width (again as a percentage).

The block "score" comes from the model, it's difficult to look at the model directly in the code
due to the weird metaprogramming approach used (it comes from another package `fvcore`,
[`fvcore.common.registry`](https://github.com/facebookresearch/fvcore/blob/main/fvcore/common/registry.py),
via [`detectron2`'s `registry`](https://github.com/facebookresearch/detectron2/blob/224cd2318fdb45b5e22bbb861ee9711ee52c8b75/detectron2/utils/registry.py#L5)),
which instantiates a module-wide 'registry' of architectures which get recorded through the
`@META_ARCH_REGISTRY.register()` decorator
([see search results here](https://github.com/facebookresearch/detectron2/search?q=META_ARCH_REGISTRY)).

The block "type" is passed as the label of predicted classes list (`pred_classes.tolist()`).
