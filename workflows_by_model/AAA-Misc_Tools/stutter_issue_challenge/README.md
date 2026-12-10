# THE MINIMAX H3 VIDEO MODEL STUTTER CHALLENGE

See two example clips with the issue in `\workflows_by_model\AAA-Misc_Tools\stutter_issue_challenge\example_clips_with_issues\` *(some people said they couldnt see it on the YoutubeVideo I posted about it here [https://youtu.be/TxulBPSSTXI?si=ynyYb3ORRVqqGAzB](https://youtu.be/TxulBPSSTXI?si=ynyYb3ORRVqqGAzB) )*

**Issue**: certain movements trigger a stutter frame every second or so in resulting video clips. It seems to relate to models that output 24fps but are trained on 30fps or 25fps. This is an assumption.

**Fix**: fl2va model (int8 pruned convrot) works with one lora so far:

- *"minimax_h3_fl2v_turbo_8step_v1.2_768p_pruned_avg_rank_24_bf16.safetensors"* which can be downloaded from
https://huggingface.co/Kijai/MiniMax-H3_comfy/blob/main/loras/minimax_h3_fl2v_turbo_8step_v1.2_768p_pruned_avg_rank_24_bf16.safetensors

**The challenge**: find other loras that stop the stutter with the Fl2va model and any loras that work with Ref model *(so far none have)*.

**Test prompts**: some test prompts are provided that all caused it. **The trigger** is the particular motion of camera up/down or left/right + subject moving forward/backward, or left/right. The combination  seems to lead to the stutter other situations it doesnt appear, or just isnt noticeable.  

**Post valuable info or confirmed solutions only to**: If you have a demonstrable fix or genuinely useful information on this issue, then email me at mark@markdkberry.com , or post to one of the github issues that are open about it. 

[https://github.com/Comfy-Org/ComfyUI/issues/15426](https://github.com/Comfy-Org/ComfyUI/issues/15426)





