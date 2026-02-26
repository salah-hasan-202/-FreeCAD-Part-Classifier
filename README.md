Every AI model that understands mechanical geometry needs one thing before anything else: labeled data. 
This tool bridges the gap between a CAD professional's existing part library and a production-ready 
machine learning dataset. Drop in a folder of FreeCAD .FCStd files — bolts, brackets, shafts, housings, 
plates — and this classifier extracts 10+ geometric features per part (volume, surface area, face count, 
bounding box, aspect ratio) and predicts the part category with confidence scores. No manual labeling 
required to get started. The rule-based engine works out of the box; plug in your own labeled CSV and 
train a Random Forest for even higher accuracy. Output is clean JSON and CSV — ready to feed directly 
into any ML training pipeline.
