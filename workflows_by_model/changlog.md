## UPDATES TO WORKFLOWS

*I cant promise to keep this perfectly updated but will try. This will note changes in the workflows and dates of change*

## 11th December 2026 (AEST)

- video link explaining current dialogue methods using TTS - [https://youtu.be/hgiVuIamSIQ](https://youtu.be/hgiVuIamSIQ)

- updated Minimax TTS workflow with latest improvements on audio results v9

## 6th December 2026 (AEST)

- added two example clips with stutter issue for anyone to download from the `\workflows_by_model\AAA-Misc_Tools\stutter_issue_challenge` folder as some said they could not see it on the YT video explainer [here](https://www.youtube.com/watch?v=TxulBPSSTXI) 

- moved old "Minimax H3 Image Editing" workflows to the superceded folder because these were using the video model, not the new release of the H3 Image model. I will share workflows on that in the future as it is now my main go-to image editing model, but those are no longer as good, so have been removed.

- Added "workflows_by_model\AAA-Misc_Tools\Cadence_SKIP_ASSIST_001_v1.json" for fixing video clip stutter issues, made by Hudduddud on discord, details in the workflow.

- Added "the stutter issue challenge" to "\workflows_by_model\AAA-Misc_Tools\stutter_issue_challenge\README.md" if anyone can solve the missing pieces read that and let the community know.

## 3rd December 2026 (AEST)

- Updated drozbay inpainting crop workflow (Minimax) to use x3 subjects for ref images. Tested working. "workflows_by_model\Minimax-H3\Masked-Inpainting" v14.

## 2nd December 2026 (AEST)

- added Agent skills folder `workflows_by_model\Minimax-H3\Agent-skills\`
	- Added the `Ryko Method` of prompting to Agent skills folder for Minimax H3 video
	- Added Minimax Official guides for prompting to Agent skills folder for convenience.

- Updated AV Bridge workflow to new version, minor changes to info in it. `\workflows_by_model\Minimax-H3\Bridge-2-Videos\MBEDIT - AV Bridge_v11.json`

## 20th November 2026 (AEST)

*I moved all workflow changes from every folder into this file "changelog.md" and will keep it maintained with workflow changes.* 
*The README.md in this folder will now become purely informational. It's a wip.*


## 18th November 2026 (AEST)

1. **New workflow for higher quality Minimax H3 output:**

	- **1 hour video discussion on the workflows and making of "Sapphires Part 2"**: [https://youtu.be/SzfdZ8nfMi4](https://youtu.be/SzfdZ8nfMi4)

	- **6 min video of** [Sapphires Part 2 - "Second Victim"](https://youtu.be/5aFK6jr-PN4?si=Xwuoz_VJX-aAUREH)


	**Folder**: `Minimax-H3\`
	
	**new workflow**: `MEDIT-Higher-Quality-Storyboard_FastGen_vXX.json`
	
	*This is for making higher quality video clips. This is the same as the "fast storyboard" workflows but I have changed out the loras because I discovered later loras (dmad, pdmd, pika etc...) all damage character consistency. I didnt care much with parody creation but working on my higher quality projects it matters. So I tested all of them going back and I recommend using Loras that were created in the first few weeks of turbo loras being out. I use FlashGen here but early ones work better to keep consistency. This also helps me stay out of the endless "new turbo lora testing" frenzy.* 
	
	**Here is my current video pipeline workflow process using this workflow** in the first step for getting results.

	- **1st sampler, time taken to test the prompt to get it structured is about 6 mins per go at 0.4mp for a 15 second clip. (on 3060 RTX 12GB VRAM).**
	- **Then when its working, I let it run through the 2nd upscaling sampler to 1mp takes about 25 mins.**
	- **The second step I use the upscaler workflow (`MBEDIT - MH3-rv2v_PixelSpace-Upscaler-CtxtWndws_vXX.json`), v2v that result to 2mp takes another 25 mins (or 3mp if I really need it but takes longer).**
	- **then face fixing (pushing faces into the original video at 1mp) and so on, add the same time again, maybe longer depending on whats needed.**
	- All that just for a 15 second video clip!

2. **New SDR to HDR video converter workflow**:

	**Folder:** `workflows_by_model\AAA-Misc-Tools`
	
	**Workflow**: `MBEDIT - RTX-Video-To-HDR-convert_vXX.json`
	

	- **I tested this out and found it to be useful on shots that needed colou or exposure rescuing once I went into Davinci Resolve.** I used this on one shots from [Sapphires Part 2 "Second Victim"](https://youtu.be/5aFK6jr-PN4?si=Xwuoz_VJX-aAUREH)
	 at 01:29 the woman looking through the gate. It helped stop some issues in the original as I had some color problems in that shot that needed adjusting to match the others around it.
	 
	 - **The settings for output are set in the workflow as they are because its the only format that will work in the free version of Davinci Resolve.** *(If the price of GPU's ever comes back down I will buy DR as it is such a good tool)*.
	 

	
3. **Various workflows updated or new ones uploaded**:

	- **I'm switching all "resize nodes" in image pipeline workflows to use "lanczos" not "nearest-exact"** after discovering bad pixellation in the latter.
	
	- **A depthmap workflow has been added** to `workflows_by_model\AAA-Misc-Tools` I use it to blend depthmap and pose when fixing new camera POV and restyling an image, and talk about that in [this video](https://youtu.be/coFrX01h49M?si=p-C2IS9_4HorPcYY) .
	
	- **renamed my main Qwen 2.1 workhorse workflow** to `MBEDIT-QWEN-2.1_image-edit-i2i_vXX.json`
	
	- **Lots of testing with Z-Image i2i for fixing skin has taken place** and I updated the workflow with new model (int8 convrot) and new settings and info on what I have changed and why `MBEDIT-i2i-zimage_add-realism_vrsXX.json`
	
	- **Even my Klein workflow that I never touch got an update**, with the lanczos resize setting mentioned above, now its on, `MBEDIT-Klein_image_edit_9b_fp8_vrs24.json` 
	
	
---

## 4th November 2026 (AEST)

*NOTE: it's getting ridiculous the amount of turbo loras to test and it's making it hard to land on a perfect combo. I've improved the previous workflow for storyboarding here by changing a few out, but also provided several other updates which are listed below.*

**Video discussing the below**: [https://youtu.be/-GEu-OWtGMs](https://youtu.be/-GEu-OWtGMs)

1. **New Fast Storyboard workflow** *(will replace old one which is renamed but kept in if people want to use it)*

	**Folder**: `Minimax-H3\`
	
	**new workflow: "MEDIT-Fast-Storyboard_MMH3_-DMAD-PDMD-VBVR_vXX.json"**
	
	**previous workflow:** *"MEDIT-Fast-Storyboard_MMH3-DMAD-Taomate-VEDA_v8.json" is now renamed (was "MEDIT-Fast-Storyboard_MMH3_v8.json")*

	
	*I've tested and swapped out a lot in this new version to improve speed and quality of results. Its far from perfect and these "Fast Storyboard" workflows are not meant to be high resolution or perfect results. They are about trying to find a balance between SPEED vrs QUALITY for acceptable quality storyboard ideas. Higher VRAM GPUs will be able to bump up these settings. It's tweaked for the more challenged low and mid VRAM crowd. But check out the updated v2v Upscaler-detailer workflow mentioned later in todays release where I get to 3mp with 8-second video clip in 30 mins.* 
	
	*(If you can use the Sol VAE which requires nightly update of Comfyui then it will bring speed down to 13 minutes for a 15 second video to 0.8mp on a 3060 RTX.)*
	
	**Changes in this workflow for this new version:**
	- **"sol vae" I am using only in the 1st sampler.** its good quality but does give a hit, but halves the time of the normal vae which remains for the second sampler. *(needs comfyui update)*.
	- **2nd sampler changed manual sigmas works better**
	- **I am back to using the ref base model** *(Singularity was good but had some problems)*,
	- **VBVR lora str 1,** *(you could try swapping this out with Singularity Loras if you wanted. VBVR provides excellent physics fixes in motion that the base ref model needs else people walk through tables and stuff)*
	- **DMAD strength 1.0,**
	- **PDMD 4 step at 0.5 replaces taomate as it works well on 4/5 steps (taomate needed 8 or more)**
	-  **er_sde/beta back in again for 1st sampler instead of lcm/simple but if I get dialogue sound issues lcm/simple can be better.**
	- **Pika lora** (I found this best for dialogue audio in 2nd sampler stage and str 1)
	- **No longer using VEDA or sol attn** as both impact result more than I want so removed for this workflow.
	- **Added RTX Nvidia x2 upscaler into the 2nd Sampler group** 
	
	**File links for the above:**
	- sol vae (needs comfyui update to nightly) - https://github.com/Comfy-Org/ComfyUI/pull/17411
	- singularity lora v1.3  https://huggingface.co/davesnow1/Loras/blob/main/minimax_h3_singularity_V1.3_lora_avg_rank_276_bf16.safetensors
	- singularity lora v2 https://huggingface.co/Kijai/MiniMax-H3-experimental/tree/main/loras 
	- PDMD 4 step lora  https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/loras/minimax_h3_pdmd_4step_lora_avg_rank_57_bf16.safetensors
	- VBVR H3 lora  https://huggingface.co/LiconStudio/Minimax-H3-VBVR
	- DMAD lora https://huggingface.co/Kijai/MiniMax-H3-experimental/tree/main/loras
	- Pika lora (I used kijais low rank lora) https://huggingface.co/Kijai/MiniMax-H3_comfy/tree/main/loras/Pika

2. **x2 New MMH3 image edit and creation workflows**

	**Folder**: `Minimax-H3\MMH3_Image-Editing`

		"MBEDIT - MMH3-QuintForms-image-creation-t2i-8k_vXX.json"

		"MBEDIT - MMH3-Ryko_Image-edit_vXX.json"
		
	*These are interesting but not sure I used them properly and cant see a use case where I would choose them over image editing models. It is using Minimax H3 for image creation and editing. Needs further testing.*

	- **QuintForms is for 8K single image creation and is rescaled down to 2K for final result.** It's very good at what it does as text-2-image creation, but I tested it with fl2va model using ref images, and couldnt get it to keep character consistency well enough to impress me. Probably something I was doing wrong or maybe it is best just as text-to-image.

	- **Ryko's is for image editing** and is slightly more useful for me if I was swapping hair colour or doing something like that but again I'd probably reach for QWEN or Klein before using this. Maybe it can be used for changing camera angles. I didnt test either further.


3. **x1 new MMH3 text to speech (TTS) workflow**

	**Folder**: `Minimax-H3\MMH3_TTS`

		"MBEDIT- MMH3-Fast-audio-TTS-only_vXX.json"

	***This is useful when I can't get the right people saying the right dialogue parts. I then run both characters through this workflow one at a time, it takes less than a minute for 15 second dialogue.** I can then edit the result into the post-production Voice Over as a dub editing into the voice. If there is any speed to lip sync discrepancies, Davinci Resolve is good at changing speed of dialogue audio to match. VO is then accurate sounding to the rest of the shots (that did work) and fixed in post*.


4. **Update to v2v Upscaler-Detailer workflow**

	***This is currently now my go-to upscaling-detailer for v2v to fix faces at distance*** *(if not compositing or using drozbay swap-out workflow).*

	**Folder:** `Minimax-H3\Upscalers`

	**Updated Workflow**: `MBEDIT - MH3-rv2v_PixelSpace-Upscaler-CtxtWndws_v4.json`
	
	*I swapped out the previous lora for Pika and made some changes to the sampler; now using Euler or LCM and setting manual sigmas to `0.7, 0.49, 0` has enabled me to get to **3mp output with 8-second video (rv2v) in 30 mins.** You could do any length if you had the time, since this uses cknpdx context windows to achieve it. This greatly improved faces at distance.*

	*I will do a short video on results and findings at some point. See the YT channel.*

---

## 21st October 2026 (AEST)

**Video (15 min) relating to the below** - [https://youtu.be/Rip9uu6AVSA](https://youtu.be/Rip9uu6AVSA)

1. **New Workflow: `Prompt-Creator\MBEDIT-MiniMax-H3-1038lab_Promptor_vX.json`**

	Download from - https://github.com/1038lab/ComfyUI-MiniMax-H3-Promptor
	
	*This has some small issues, but works really well to connect to an LLM via API, and then use it to build out prompts from your summarised ideas. The qwenvl3 model will look at images and videos and describe them for the prompt. It's pretty fast too.*
	
	**I use this for my parody channel or roughing out ideas quickly, so I can work in a creative flow and quickly build and test prompts for each new shot.** I would not use it for my musicals or stageplays as I want more control to define each shot myself with those.

2. **Workflow update**:
	
	- **Updated the shift_audio setting from 3 to 2 in ModelSamplingMinimaxHE node** in `Minimax-H3\MEDIT-Fast-Storyboard_MMH3_v7.json` as it improved audio quality when used with LCM/Simple in the 1st sampler *(havent tried with er_sde/beta or euler/simple yet)*.
	
3. **Housekeeping**:
	
	- *I moved the upscalers that I don't use currently into the `\Upscalers` folder.*
	
	
	
	



---

## 17th October 2026 (AEST)

**New Workflow: `MEDIT-Fast-Storyboard_MMH3_vXX.json`**

### ***Faster Storyboarding For Faster Content Creation***

**Video explainer (22 mins):** [Fast Storyboarding LowVRAM Minimax H3 on YouTube](https://youtu.be/8r3-z6BrKXg?si=OatfAG_I-V-kH3aK)

This is now the fastest workflow I have, and the only one I need. It was developed to allow me to build out ideas without stopping the creative flow. So, the last video clip created informs the action and dialogue of the next one. This has allowed me to create much faster results and to develop or redirect a story on the fly. Making the work more enjoyable. I can finish an average resolution storyboard of 10 minutes in 3 or 4 days.

- **Speed over Quality**: I lean into speed over quality now on the theory that most people care more about story than about perfect pixels. I'll keep working to improve the quality while keeping the speed down. High VRAM cards wont have this issue.
- **This workflow can finish a 20 second video clip, 864 x 480, to watchable condition in under 10 minutes on my 3060 RTX.** Under 5 minutes if I am less concerned about quality or for testing ideas.
- **A (bypassed) 2nd Sampler provides a bump up to 0.8mp finishing in under 20 minutes with higher resolution, refined and polished results**. This will retain everything in the clip the same, as nothing is changing in the workflow of 1st sampler stage.
- **You could also run the 2nd sampler stage later as a batch process on all your clips**, i.e. when all your storyboard shots are complete and you are ready to prep them before going to final cut edit.

This is the fastest way so far I have found to keep in the "creative flow" while working, and Minimax has excelled itself in making this leap possible.

#### **Weak points**: 
- **Audio is still a problem**, either low quality, wrong people doing the wrong lines, or just not behaving in some way. Most of my time is spent targetting audio issues in prompts.
- **Mouth cloning**: due to the low step count, loras can often create mouth cloning in people who should not be speaking. Resolution changes seem to cause it the most, raising the steps sometimes fixes it. The only solution is to target lips via the prompt until you can shut them up.
- **Slow talking or wrong words**: something about the speed up loras can slow the conversation down that can make it feel like it is dragging. If you get wrong or dropped words, you probably have too much going on, either extend to up to 20 seconds, or cut some out and try it again.
- **Some speed-up solutions impact action & dialogue**: each lora or speed-up node has a different impact on the results *(notes in the workflow track that in more detail)*.

#### What next?

The need for speed vrs creativity and quality is on going. But this workflow allows me to make much more content, if I don't mind the slightly lower quality (which I don't). The prompt is still the main battle ground for the reasons noted above. *Streamlining it, so I can focus on making content is my current aim.*






---

## 31st August 2026 (AEST)

*Workflow updates*: updated to v12 the inpainting minimax drozbay (AbleJones) workflow, to use upscaler in the crop mask, which improves details in faces at distance. `Masked-Inpainting\MBEDIT - MH3-drozbay_inpainting_v3.1_v12.json`

Example using SAM3 with "head" as target, `0,1` to get both women in the crop. Then tested new upscale approach on the cropped section. This was the result.

https://github.com/user-attachments/assets/51effa9b-86e3-4c70-ae01-47b77b1c2a8e

---

## 30th August 2026 (AEST)

***Three super useful utilities. Workflows added and custom nodes required to use them below and in notes of workflow.***

*A brief YT video on using them can be seen here* - https://youtu.be/7xaA4tU3hDU

### 1. *Targetted Masked Character Swapping (Inpainting from AbleJones AKA Drozbay)*

*This is really useful for swapping faces at distance or swapping characters in to a video.*

- *His workflow and further info on his workflow method from drozbay PR here*: [https://github.com/Comfy-Org/ComfyUI/pull/15375](https://github.com/Comfy-Org/ComfyUI/pull/15375)

- **Drozbay custom nodes**: [https://github.com/drozbay/MaskVidExperiments](https://github.com/drozbay/MaskVidExperiments)

- **My adapted workflow is here, (original examples in the links above)**: `\comfyui_workflows\workflows_by_model\Minimax-H3\Masked-Inpainting\MBEDIT - MH3-drozbay_inpainting_v3.1_vXX.json`

*(The below shows some minor issues as well but they can be dealt with in the workflow. This is all wip, test and measure)*

https://github.com/user-attachments/assets/4eebabc3-a586-41eb-ab2c-025efa0b8e28



### 2. *AV Bridging (Seitanism)*

*This is for bridging two video clips with 192 frames (5 seconds) of content. End result is 15 second video of cohesive content with the two clips "bridged". You can prompt to adapt that. Excellent for bridging two shots, the only issue is how to upscale the resulting 15 second video clip after (I have a 3060 RTX). He also has extending clips and other useful tools in the custom node that I haven't tested yet.*

- **"Seitanism" custom node**: [https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef](https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef)

- **My adapted workflow is here, (original examples in the links above)**: `\comfyui_workflows\workflows_by_model\Minimax-H3\Bridge-2-Videos\MBEDIT - AV Bridge_vXX.json`

 *(The below shows a 15 second clip, the middle 192 frames, i.e. 5 seconds, have been created by the workflow and the results are pretty good, just need to figure how to upscale it now)*.

https://github.com/user-attachments/assets/d033a0c6-b6e5-4fbd-993b-e737d43d2418



### 3. *Cinematic Multi-Shot Coverage (Ethanfel)* 

*This is perfect for getting new camera angles. It's fast and I use it to screen shot the last frame of a video and quickly change angle for referencing positions in the next shot. I use this with ref image character sheets and its making dialogue scenes fun again because I can get in a creative flow, rolling into the next shot and changing the blocking or camera angle quickly, if it suits me.*

- **Cinematic multi-shot from Ethanfel**: [https://huggingface.co/ethanfel/H3_Cinematic_Multishot_Coverage](https://huggingface.co/ethanfel/H3_Cinematic_Multishot_Coverage)

- **My adapted workflow is here, (original examples in the links above)**: `\comfyui_workflows\workflows_by_model\Minimax-H3\Camera-Angles\MBEDIT - H3_Cinematic_Multishot_Coverage_vXX.json`

*Below is an example of the result of giving it the first shot you see, it was finished very quickly and gave me great new camera angles for the next dialogue shots. This helps me to roll with new ideas and keep in the flow adapting to them, while developing the dialogue scenes.*

<img width="1309" height="839" alt="cinematic multishot- example" src="https://github.com/user-attachments/assets/00c82885-6ff1-46b0-bdc4-17a1674fc8bf" />


---

### 26th August 2026 (AEST)


**My video pipeline process is now the following**:

***For a 21 min YT video discussing use of these workflows click [here ](https://www.youtube.com/watch?v=7oVus2zN518)***  

1. `MBEDIT - MH3-r2v_2Pass-LatentUpscaler_v5.json` 8 second video to 1mp using 5 ref images *(16:9 took 20 mins, while 2.50:1 took 15 mins).*

Example of end result here (1mp):

https://github.com/user-attachments/assets/9abb2374-cef0-4647-8364-16498a3ac600




2. `MBEDIT - MH3-rv2v_PixelSpace-Upscaler-CtxtWndws_v3.json` to upscale the previous result to 2mp. It improves quality and is best I can get so far *(16:9 took 25 mins. However 2.50:1 also took 25 mins and had a slight quality hit so might find alternative settings for that aspect ratio. 16:9 is good though.)*

Example of final result here (2mp):



https://github.com/user-attachments/assets/f4e6968f-1d72-475a-b804-a885ada290ea



*Total time is about 45 minutes for 8 second video at 16:9 which is slow, but this is where it is at for 2mp quality at this time with Minimax H3. (on a 3060 RTX 12 GB VRAM, 32GB system ram using 5 ref images (x1 environment, x4 character sheets)*.

3. **If the above still needs a polish, the USDU-HuMO workflow** (see the relevant model folder) is a good way to take the edge off the speckleding. Takes 8 sec clip, resizes to 1920 on the long edge, manually set the tiling to be 2:3 ratio of your aspect ratio final size, and it will be done in 15 mins. It might chop the last frames off a 192 frame video.


### 1. workflow update


*workflow update*: `MBEDIT - MH3-r2v_2Pass-LatentUpscaler_v5.json`

**Changes made**: *basic improvements to speed and quality. This will now serve as first step creation to 1mp in 2 sampler pass using ref images (x1 environment, x4 characters).*

> Changed light2xv lora to comfyui official one seemed to slightly improve quality, increased strength to 0.8. testing change of sampler and scheduler in 1st pass to euler/simple (was er_sde/beta) to make it faster, kept it at 8 steps. Reduced 2nd pass to 1mp (was 2mp) and 3 manual sigmas (was 5). this finished 8 seconds clip to 1mp (16:9) in 20 mins. Taek result to final run through context windows upscaler to polish eyes at 2mp. *(I'm still fighting speckleding eyes during motion at this time)*. Bypassed the chunk nodes seemed to do nothing. Less is more so leaving it that way. Looking at ways to speed this up while raising quality now. Removed "save video" and replaced it with "VHS Combine" node due to issues with file numbers not the same between png and mp4 output.

### 2. workflow update

*workflow update*: `MBEDIT - MH3-rv2v_PixelSpace-Upscaler-CtxtWndws_v3.json`


**Changes made:** *minimal changes to lora and video saving output node*.


> Changed light2xv lora to comfyui official one seemed to slightly improve quality on other workflow, increased strength to 0.8. Removed "save video" replaced with VHS Combine as not saving png workflow out properly named. Testing as basic 2mp upscale-polisher after running through 2pass latent upscaler to create 1mp. Adjusting settings to suit. Fighting minor issue with speckleding eyes still in final results. Kept settings as *er_sde, 0.75 start sigma, 2 steps* for now.

---

### 25th August 2026 (AEST)

**Today**: *updated context windows upscaler workflow, changed video output method*

**workflow update:** `MBEDIT - MH3-rv2v_PixelSpace-Upscaler-CtxtWndws_v2.json` 

> **Fixed issue with weak ref image use**.  switched out the "batch image" for "MMH3 Image List" node has resolved it. More tests with sigma settings, for dialogue scene got stronger results with Clownscheduler node set to 0.75 start_value, "simple" scheduler,  2 steps. Still using "er_sde" sampler. Changed video output to use newer method with png workflow save.




---

### 23rd August 2026 (AEST)

**Today**: *Upscaler workflows in pixels space and Latent Space. If you want the best, see #3.*


#### **1. FIXED DIALOGUE ISSUE IN V2V "PIXEL SPACE" UPSCALER WORKFLOW**:

*Takes around 25 mins for 8 sec dialogue scene, x5 ref images, output 1mp on a 3060 RTX (12GB VRAM)*

- *workflow renamed and updated to:* `MBEDIT - MH3_rv2v_PixelSpace_Upscaler_v18.json`

*(Note that this workflow was previously called "MBEDIT - MH3_r2v_SingleSampler_Detailer_v17.json" and the old version can be found in "\superceded" folder)*

**Changes in this update:** *It works for dialogue scenes now, but it isnt my preferred choice for upscaling dialogue scenes. It is best for fixing "faces at distance" where no mouth movement lipsync is required. The Latent Space upscaler (see #2) is stronger for dialogue scenes & lipsync upscaling. And #3 below is probably the best.* 

***FIXED: issue with dialogue lipsync mouth movement degrading when upscaling, is now resolved.***


*Notes on changes*:

> **Error found in the audio latent connection order** up to and including v17, `MBEDIT - MH3_r2v_SingleSampler_Detailer_v17.json`. It was pulling the audio latent from the H3 reference to video node (using the prompt) instead of the inbound video (video audio). This is now fixed and tested working with dialogue scenes. Adjust denoise to taste.

> **NOTE: if you have silent video inbound then you will need to provide audio of some kind for this worklow to function without error**. I have added in an audio loader node. Just use any mp3 of music or sound. If you prompt N/A in sound description it will use it, but if you prompt for some music it will likely use the prompt not the inbound audio.

#### **2. LATENT SPACE UPSCALER FOR DIALOGUE SCENES - DUAL PASS**:

*Takes around 30 mins for 8 seconds dialogue scene, , x5 ref images, output 1.4mp on a 3060 RTX (12GB VRAM).*

- **New workflow**: `MBEDIT - MH3-r2v_2Pass-LatentUpscaler_v1.json`

- **Custom node required:** uses https://github.com/LBH-123-AI/Comfyui_Minimax_h3_latent_Upscaler

*Notes on use*:

> This workflow adaptation was created to address dialogue issues in the "pixel space" upscaler/detailer *(which works now but has caveats for lowVRAM GPUs)*. This is a Latent Space upscaler. It requires character ref images and good prompting as a start point. This workflow runs through 2 samplers and does the upscaling before the second pass. Details on use are in the workflow. This workflow is better for dialogue scenes, as the results are stronger in early tests and I can get to 1.4mp for 8 second video clips on my 3060 RTX where I cannot get above 1mp on the pixel space upscaler for 8 sec long video clips with dialogue (with x4 character ref images).

#### **3. CKINPDX "PIXEL SPACE" UPSCALER WITH CONTEXT WINDOWS**: 

***Best Upscaler-Refiner I tested so far and fastest - I was able to upscale an existing 8 second dialogue video clip to 2mp in 26 minutes on a 3060 RTX.***

*This offers "context windows" plus an upscaling step, so splits longer videos in to multiple runs, thus reducing VRAM. This means higher resolution is possible with existing clips.* 

- **New workflow**: `MBEDIT - MH3-rv2v_PixelSpace-Upscaler-CtxtWndws_v1.json`

- **Custom node required:** I used only some of the nodes from https://github.com/ckinpdx/ComfyUI-MMH3Tools but if you have a good GPU I recommend using their workflows for optimum results.

*(NOTE: if you have a decent GPU then maybe try ckinpdx example workflows instead of mine, they use 5090 GPU in development. I have adapted from it taking only the parts I needed for it to work on my 3060 RTX 12GB VRAM)*.

> This was tested with 1824 x 736 video inbound and so only needed a refining pass. Being able to get to 2mp was the magic. I wasnt expecting it to be as fast as it was since it split the 192 frame run into 2 "chunks" or context windows and ran them both through the VRAM seperately. I havent tested longer than 8 second videos with it, but it should be good for it even to 2mp.


---

### 21st August 2026 (AEST)

**workflow update (info):** `MBEDIT - MH3_r2v_SingleSampler_Detailer_v17.json`

**Useage**: a refiner/detailer using v2v with low steps and low denoise to fix "faces at distance" using ref images for consistency, *(see notes from 20th August 2026 for more details on it).*
	
- **NOTE**: <span style="color: red;">***This workflow is great for visual shots but isnt working very well for dialogue shots, and will likely remove the mouth movements somewhat. So, I wont be using it for those at this time. If I find a solution I will update. Most dialogue shots I do close up anyway, so will have to find a solution that runs in the same workflow as they are created. This means I will likely now have to test a Latent Upscaler for dialogue shots, but will still use this workflow for non-dialogue video clips as it works well for fixing "faces at distance".***</span>


---

### 20th August 2026 (AEST)

*Video explanation about the v2v refiner workflow described in the video*

**YT 15 min explainer video - "Minimax H3 - v2v Fixing Faces At Distance"** can be viewed here -  https://youtu.be/d1h5-E7NpuY

*Updated workflow: `MBEDIT - MH3_r2v_SingleSampler_Detailer_v16.json`* 

> The results of this workflow have been amazing, and I am using it to fix up all my previous clips using character refs. Best of all it's fast because 3 steps are enough (with Lightx2v lora), completing in 20 mins (on my 3060 RTX) for 5 secs, 8 secs, or even 10 seconds. I have to reduce the resolution to avoid oom as the clip length increases, making the final time the same in each case. My results come out between 1mp to 2mp depending on length, and have excellent face structure at those sizes. See the video explanation above for details. An example video clip is shared below on 17th August 2026 of the ballerina leaving a stage and kissing the woman on the cheek as she does so. This is by far the best refiner/detailer I have used to date. 

> Note: This workflow does not use latent upscaling, and tbh I probably wont bother testing that now since this works to the quality I need, while latent upscaling will probably need full steps run on it, making this workflow faster. I also mention in the above video about a stuttering problem discovered when "double sampler" is used with Minimax in the same workflow run. For some reason it works better if you save out to pixel space first (as a video clip), then run the entire thing again through a fresh start workflow.

**My video creation pipeline from this point on will be**:

1. Create a 480p video using any model (LTX, H3, Bernini, or other) - *takes 10 mins on average (3060 RTX)*.
2. Run the result through the above workflow upscaling to 1mp or 2mp depending on clip length - *takes 20 mins on average*.

The result from this are easily good enough as final clips. This makes it the fastest and highest qualty approach I have found to date, and all with ref image based character consistency.

(*Still to research and videos will be done on inpainting/masking to swap things, extending videos, and dialogue. All with Minimax H3 model*.)



---

### 18th August 2026 (AEST)

- updated workflow `MBEDIT - MH3_r2v_TurboLora_v27` *(v26 had Sampler to vae decode nodes unplugged that made it fail to run and wasnt obvious why)* 


---

### 17th August 2026 (AEST)

#### **H3 as a v2v detailer is giving astoundingly better results**

*new workflow: `MBEDIT - MH3_r2v_SingleSampler_Detailer_v11.json` added*

**Example video** *(right click to download, < 6mb file size)*:

**Bernini-clip_into-Minimax-0.4denoise-3steps_25mins**:

https://github.com/user-attachments/assets/d7802b22-7db8-4156-b36f-ddfc1aed74c7


*I havent shared the original Bernini clip only the result after detailing. The original clip was 832 x 480 and low res. I used good prompting and three ref images: x1 the first frame in high resolution, x2 ref character images.*

> With this workflow, I've ripped out the 1st sampler from the dual sampler workflow and just left the 2nd detailer sampler in. I am now using video clips created elsewhere (Bernini, LTX, Minimax, whatever...) and passing them through Minimax H3 as a v2v detailer. The results are amazing. This is by far the best detailer workflow I have tried. Notes in the workflow itself should give you enough to go on. I dont know why I didnt think of this before. Its also a lot faster as I can do less steps which also means more VRAM free to push slightly higher resolution. 



---

### 15th August 2026 (AEST)

- renamed a previous workflow for clarity `MBEDIT - MH3_r2v_TurboLora_v26` *(was MBEDIT-MMH33_r2v_TurboLora_v26.json)*

#### **H3 Dual-Sampler Upscaler (best yet)**

*added workflow `MBEDIT - MH3_r2v_DualSampler_v12.json`*

**Example Videos** *(right click to download, < 6mb file size each)*:

**int8-1120x448-8secs-45mins**:

https://github.com/user-attachments/assets/5637e696-9b9d-4194-a6bf-9243409b860d


**w4a8-1280x512-8secs-55mins**:



https://github.com/user-attachments/assets/5f88c687-840f-43ec-91ec-31952cc772e4



*Both the above were from ref images into the H3 model 1st sampler set at those sizes then upscaled x1.5 between samplers in pixel space and run through the final sampler to produce final result. x4 ref images for characters and x1 for environment was used.* 

> This works using 2 samplers and the same H3 model for both. In between the samplers it comes out to pixel space, upscales x 1.5 using RTX NVDIA (or use your preferred upscaler, dont just resize it) and then passes it through the 2nd upscaler at low denoise. This is the best results I have seen so far, but it ooms very easily and takes 40 minutes or more to finish *(on my 3060 RTX 12 GB VRAM with 32 gb system ram)*. More info in the notes of the workflow. Use the w4a8 model to reduce ooms and get higher resolutions *(I can go in at 1280 x 512 x 8 seconds without oom takes 55 mins)*, or use int8 model for lower resolution but slightly better quality *(I use 1120 x 448 x 8 seconds takes 45 mins)*. I havent been able to decide which looks better, more tests needed. At this time it is the best I have achieved. One bonus is if you oom you can run the preview saved video through just the 2nd sampler using the same seed and it works fine, but for long-term solutions that is not ideal.

---

### 13th August 2026 (AEST)

`MBEDIT-MMH33_r2v_TurboLora_v26.json`

video on this is here https://www.youtube.com/watch?v=cTVXNlHqfAI

I am now using `comfyui kitchen attention` *(sage attention is disabled but nodes are in workflow as some find it faster, some not)*. If you can do it go for 2mp with Minimax H3 i2v. If you cant (I only get 5 seconds, any more ooms) then you may find faces at distance difficult to fix in r2v runs of Minimax. The video above also discusses the other methods I use (USDU and LTX) to fix face at distance issues when needed. It's still a wip.  


---

### 10th August (AEST) 2026

I was suggesting LTX as an upscaler before, but as of 10th August (AEST) 2026 I am suggesting trying to get to 2mp in Minimax H3 instead even with LowVRAM it can be done with short i2v videos. Then you keep the benefit of the power the model has to maintain accuracy of your ref image characters. 

See the video here https://www.youtube.com/watch?v=Os3yFgYHJ1Q for why I am now suggesting it and more info on the current workflow: `MBEDIT-MMH33_r2v_TurboLora_v12.json`
There are more methods in the pipeline I will share them as I know them and update this and the Patreon and YT channels with the information as soon as I know more. 
