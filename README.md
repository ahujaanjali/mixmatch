# MixMatch: AI-Powered Closet & Outfit Matching

MixMatch is a closet app that uses AI to help you organize your clothes and figure out what goes together. Upload a photo or paste a link to a clothing item, and the app figures out what it is, cuts the item out of the photo, and sorts it into your closet. I'm also building a machine learning model that predicts whether clothing items make a good outfit.

## Features
- **AI item analysis:** upload a photo or paste a product link, and the Google Gemini API detects the item's type, color, and details
- **Automatic cropping:** an SegFormer human-parsing model finds the clothing item in a product photo and cuts it out from the background
- **Digital closet:** browse your items as cards and filter by category, color, and size
- **Outfit matching model (in development):** a model trained on Polyvore outfit dataset to predict whether two clothing items go together; trained and tested separately, not yet connected to the app

## How the Outfit Matching Model Works
The model looks at two clothing items and gives a score for how well they go together.

1. Each item's photo goes through **ResNet-18**, an image recognition model that was already trained on millions of photos. I retrained its last layers to focus on clothing.
2. The model turns each item into a list of numbers that describes its style (an "embedding").
3. It measures how close the two items' descriptions are. Items with similar styles end up close together.
4. A final layer turns that distance into a score: close means they match, far means they don't.

### Training
- Trained on **Polyvore**, a public dataset of thousands of real outfits put together by people on a fashion website
- Tested on clothing items the model never saw during training (disjoint Polyvore dataset), so the results show how it handles new items

### Results
I measured performance with **AUC**, a score from 0.5 (random guessing) to 1.0 (perfect).

| Model | AUC |
|---|---|
| Before training | ~0.55 |
| After training (test set) | **0.83** |

## How the Cropping Works
- Uses a model called **SegFormer**, which labels every pixel of a photo with what it shows (shirt, pants, hair, skin, and so on)
- The app keeps only the pixels that match the item's category, then cleans up the edges
- Pixels the model isn't confident about get removed, which fixes problems like hair or skin showing up in the cutout
- If cropping fails (for items like accessories or shoes), the app still saves the original photo

## Tech Stack
- **Frontend:** React, JSX, Tailwind CSS
- **Backend:** FastAPI (Python)
- **Database:** Supabase
- **AI & Machine Learning:** PyTorch, ResNet-18, SegFormer (Hugging Face), Google Gemini API

## Status / Next Steps:
- Connect the outfit matching model to the app so it can suggest and score outfits
- Improve the model by teaching it to compare items based on their type (like tops vs. shoes)
- Add reinforcement learning to personalize outfit suggestions over time
- Support shoes and jewelry, which the current cropping model doesn't handle

## Running It
**Backend**
```bash
pip install -r requirements.txt
uvicorn main:app --reload
```
Add your Google Gemini API key to a `.env` file before running.

**Frontend**
```bash
npm install
npm run dev
```

## Background
MixMatch started as a team project through Oasis at Northeastern University (Fall 2025), where I built the original React front end. I've since turned it into a full-stack app with machine learning.
