
## Wed Aug 14 09:00 - Thurs Aug 15, 2024 17:30 (AMS)

- 2 nodes, 4 A100s per node (but 1 node did not work)
- code: [v0.0.3](https://github.com/varunsatish/llama-recipes-fertility/releases/tag/v0.0.3) (Aug 8 shipment) + config.json, tokenizer.json, tokenizer_config.json from LLama3 file + manual changes to finetuning.py
- model: Llama 3 8B, pickle
- Written by Varun, with feedback from Matt [add names here if appropriate]

What happened?
- We got Cruijff working on OSSC!
- We did not gather data about all of our experiments
- Many issues were related to not specifying enough CPUs
- Learned that we need to manually specify using 72 GPUs in OSSC (using the slurm file)
- Our throughput was originally very low (50 tps). We verified this was fixed after figuring out the CPU issue. Now we are getting around the same throughput in both Snellius and OSSC (~800 tps on minimum_working_example)
- Juanky thinks this is still low -- need to troubleshoot more
- Only 1 node was working --> apparently nodes on the OSSC (and Snellius) crash every now and then and they need to be rebooted by SURF (it says status: `drained`; in our case the crash was caused by canceling a running job; this works fine usually but apparently has a small risk of crashing a node
- Initially, we thought GPU memory is a bottleneck (because we kept getting OOM errors) until, we figured out the CPU issue. We realized that A100s on DELLA have 80GB GPU memory while OSSC A100s only have 40GB memory

What went well?
- We sprinted and achieved a goal 
- Our troubleshooting was efficient
- Came up with clear next steps for the next week

What could be better next time?
- Tracking changes and tracking experiments
- Making sure all of our code is in the environment before our booking commences 
- Incurring less technical debt
- Test code on DELLA with 40GB GPU memory to prevent discrepancies when moving code to OSSC
- Let jobs on the OSSC run through or let them stop gracefully (e.g., via exceptions or time limit) to prevent node crashing --> we should talk to SURF about this 

What manual code changes---if any---need to come out of the OSSC?

## Mon Aug 12 09:00 - 17:30 (AMS)

- 1 nodes, 4 A100s per node
- code: [v0.0.3](https://github.com/varunsatish/llama-recipes-fertility/releases/tag/v0.0.3) (Aug 8 shipment)
- model: Llama 3 8B, pickle
- Written by Varun, with feedback from Matt [add names here if appropriate]

What happened?
- False start. We were able to defeat some of the dependency hell, but we got stuck because we only had access to the pickle files (which don't work natively with llama-recipes)
- Made some progress working with Flavio and Malte on workflow between us, them, SURF and CBS. At Wednesday group meeting we decided on a plan of action which involves sending CBS zip files of our current code. 

What went well?
- Our ability to pivot to tasks given all of our setbacks

What could be better next time?
- Improve our workflow so that we are not hampered by bottlenecks out of our control

What manual code changes---if any---need to come out of the OSSC?
