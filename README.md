Bloom Filter Hash Quality Analysis
This project implements a Bloom filter from scratch in Python and evaluates how different types of hash functions influence its performance. The experiment systematically compares:
	•	(a) Collision Rate: Low vs. high collision hashes
	•	(b) Independence: Independent vs. dependent hash functions
	•	(c) Distribution: Uniform vs. biased bit distributions
	•	(d) Avalanche Effect: Strong vs. weak avalanche properties

Each scenario measures the False Positive Rate (FPR) and bit utilization to quantify how poor hash design degrades Bloom filter reliability.
A visualization (bar chart) summarizes results across all experiments.

⸻

⚙️ Key Features
	•	Custom Bloom Filter implementation
	•	Multiple hash families (good and poor)
	•	Automated FPR calculation
	•	Matplotlib visualizations for comparison
	•	Reproducible, research-style experiment design

⸻

How to Run
git clone https://github.com/<your-username>/bloom-filter-hash-quality-analysis.git
cd bloom-filter-hash-quality-analysis
python bloom_filter_experiment.py
