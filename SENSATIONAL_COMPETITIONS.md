# Sensational Competitions in MLE-Bench

Competitions where achieving SOTA would generate exciting public news coverage.
**26 out of 75** competitions qualify as sensational.

---

## Tier 1 — Blockbuster (Front-page mainstream news)

These would lead CNN, BBC, NYT. Universal concern, life-or-death stakes, or profound human significance.

| Competition ID | Difficulty | Domain | Headline Hook | Public Impact | Narrative Angle |
|---|---|---|---|---|---|
| siim-covid19-detection | High | Medical | AI detects COVID-19 from a single chest X-ray | Pandemic defined a generation; faster diagnosis saves lives and stops spread | "The X-ray that sees what a pandemic hides" |
| rsna-breast-cancer-detection | High | Medical | AI catches breast cancer in mammograms that humans miss | 1 in 8 women will face breast cancer; early detection is the difference between life and death | "She got the scan. The AI saw what the doctor didn't." |
| stanford-covid-vaccine | High | Biotech | AI cracks the code to make COVID vaccines stable without freezers | mRNA vaccines that survive a fridge could reach every village on Earth, saving millions | "The formula that could vaccinate the world" |
| ventilator-pressure-prediction | Medium | Medical Devices | AI learns the language of human breath to build better ventilators | Better ventilators mean fewer ICU deaths; simulation cuts years off device development | "An AI that learned to breathe for us" |
| aptos2019-blindness-detection | Low | Medical | AI prevents blindness in millions who have no eye doctor | 200M+ people with diabetic retinopathy; many in rural areas with zero specialists | "In a village with no doctor, the AI became one" |
| rsna-miccai-brain-tumor-radiogenomic-classification | High | Medical | AI reads brain tumors from MRI without surgery | Eliminates invasive biopsies; tells doctors the tumor's genetic secrets from a scan alone | "Seeing inside the brain without cutting it open" |
| google-research-identify-contrails-reduce-global-warming | High | Climate | AI spots invisible airplane trails that heat the planet | Contrails cause ~1% of all human-caused warming; rerouting flights is cheap and immediate | "The climate fix hiding in plain sight at 35,000 feet" |
| predict-volcanic-eruptions-ingv-oe | High | Disaster | AI predicts volcanic eruptions before they happen | Tens of thousands of lives at stake per eruption; early warning enables evacuation | "The machine that hears a volcano thinking" |
| 3d-object-detection-for-autonomous-vehicles | High | Safety | AI gives self-driving cars superhuman perception | 1.35M road deaths per year globally; autonomous vehicles could eliminate human error | "The eyes on the road that never blink" |
| seti-breakthrough-listen | Medium | Space | AI hunts for alien signals in telescope data | Answers humanity's oldest question: are we alone in the universe? | "Listening for a whisper across the cosmos" |
| vesuvius-challenge-ink-detection | High | Archaeology | AI reads 2,000-year-old scrolls buried by a volcano | Herculaneum scrolls, carbonized by Vesuvius in 79 AD, may contain lost works of ancient philosophy | "The library that burned 2,000 years ago just reopened" |

---

## Tier 2 — Highly Newsworthy (Major science/health coverage, some mainstream pickup)

Strong emotional resonance. Medical breakthroughs that save or transform lives.

| Competition ID | Difficulty | Domain | Headline Hook | Public Impact | Narrative Angle |
|---|---|---|---|---|---|
| histopathologic-cancer-detection | Low | Medical | AI spots metastatic cancer cells in tissue scans | Catches cancer that has started to spread; faster pathology means faster treatment | "Finding the one malignant cell in a million" |
| siim-isic-melanoma-classification | Low | Medical | AI identifies deadly melanoma from a photo of your skin | Melanoma kills 60K+ per year; early detection turns a death sentence into minor surgery | "The mole that almost killed her — caught by an AI" |
| rsna-2022-cervical-spine-fracture-detection | High | Medical | AI detects spinal fractures in seconds from CT scans | Missed fractures cause paralysis; rapid detection in trauma ER saves patients from catastrophe | "The fracture no one saw — except the algorithm" |
| hms-harmful-brain-activity-classification | High | Medical | AI reads brainwaves to detect seizures and brain damage | ICU patients need 24/7 EEG monitoring; AI catches harmful patterns doctors might miss | "Decoding the SOS signals inside the brain" |
| osic-pulmonary-fibrosis-progression | Medium | Medical | AI predicts how fast your lungs will fail | Pulmonary fibrosis is incurable; knowing the trajectory helps patients and families plan | "The prognosis no doctor wanted to give" |
| uw-madison-gi-tract-image-segmentation | Medium | Medical | AI maps the gut in MRI to speed up cancer radiation therapy | Cuts treatment planning from 1 hour to 15 minutes; more patients get life-saving radiation | "The map that guides the beam that kills the tumor" |
| vinbigdata-chest-xray-abnormalities-detection | High | Medical | AI reads chest X-rays and flags 14 types of disease | A tireless second pair of eyes for radiologists; catches what fatigue and overload might miss | "The radiologist that never sleeps" |
| ranzcr-clip-catheter-line-classification | Low | Medical | AI checks whether ICU tubes are in the right place | Misplaced catheters cause life-threatening complications; instant verification saves lives | "The safety check between a patient and a crisis" |

---

## Tier 3 — Moderately Newsworthy (Compelling with the right storytelling angle)

Requires narrative effort but taps into public concerns: online safety, sports injuries, drug discovery, fundamental science.

| Competition ID | Difficulty | Domain | Headline Hook | Public Impact | Narrative Angle |
|---|---|---|---|---|---|
| jigsaw-toxic-comment-classification-challenge | Low | Online Safety | AI detects toxic speech to make the internet safer | Online harassment affects millions; better moderation protects vulnerable communities | "Cleaning up the internet, one comment at a time" |
| jigsaw-unintended-bias-in-toxicity-classification | Medium | AI Fairness | AI learns to moderate without bias against identities | Biased AI censors minority voices; fair moderation means equal protection for all | "Teaching a machine to be fair" |
| nfl-player-contact-detection | High | Sports Safety | AI tracks every collision to protect NFL players from brain injury | CTE and concussions end careers and lives; understanding contact patterns prevents future harm | "Counting the hits that add up to heartbreak" |
| bms-molecular-translation | High | Drug Discovery | AI reads chemical blueprints to accelerate drug discovery | Pharmaceutical R&D takes decades; AI could slash the time to find new medicines | "Reading the molecular language of medicine" |
| champs-scalar-coupling | Medium | Drug Discovery | AI predicts how atoms interact, replacing months of quantum simulation | Faster molecular modeling means faster drug design; what took supercomputers now takes seconds | "Simulating chemistry at the speed of thought" |
| icecube-neutrinos-in-deep-ice | Medium | Physics | AI tracks ghost particles from deep space through Antarctic ice | Neutrinos reveal cosmic events — supernovae, black holes, gamma-ray bursts — invisible to light | "Catching a ghost particle from across the universe" |
| hubmap-kidney-segmentation | Medium | Medical Research | AI maps kidney tissue at cellular resolution to fight kidney disease | 850M+ people with kidney disease worldwide; understanding tissue structure unlocks new therapies | "Mapping the kidney one cell at a time" |

---

## Competitions NOT Classified as Sensational (49 of 75)

These are technically valuable but would not excite the general public. Categories include:

- **Animal/plant classification**: dog-breed-identification, dogs-vs-cats, leaf-classification, plant-pathology-*, herbarium-*, aerial-cactus-identification, petfinder-pawpularity-score
- **Wildlife/conservation** (excluded per scope): iwildcam-*, whale-*, the-icml-2013-whale-challenge, mlsp-2013-birds
- **Generic ML/tabular**: tabular-playground-*, spaceship-titanic (not in all.txt but similar), playground-series-*
- **NLP/text tasks**: tweet-sentiment-extraction, spooky-author-identification, text-normalization-*, facebook-recruiting-*, google-quest-challenge, chaii-*, tensorflow2-question-answering, detecting-insults-in-social-commentary, us-patent-phrase-to-phrase-matching, billion-word-imputation, learning-agency-lab-automated-essay-scoring-2, random-acts-of-pizza
- **Technical/niche**: AI4Code, alaska2-image-steganalysis, cdiscount-image-classification-challenge, denoising-dirty-documents, h-and-m-personalized-fashion-recommendations, hotel-id-*, imet-2020-fgvc7, inaturalist-2019-fgvc6, kuzushiji-recognition, multi-modal-gesture-recognition, new-york-city-taxi-fare-prediction, smartphone-decimeter-2022, statoil-iceberg-classifier-challenge, tgs-salt-identification-challenge, tensorflow-speech-recognition-challenge, freesound-audio-tagging-2019, nomad2018-predict-transparent-conductors
- **Meta-AI**: lmsys-chatbot-arena, cassava-leaf-disease-classification (excluded as food security/conservation)
