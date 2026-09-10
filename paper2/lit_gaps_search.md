# Paper 2 literature-gap search: prior-art check for the rig specification-and-verification protocol

Search method: 58 web searches (budget 120) run 2026-09-10 against the six angles listed by the completeness critic. Every citation below comes from a returned search result with a URL. Author lists, years, or details that the search snippets did not confirm are marked UNVERIFIED. Full texts were not read; "not reported" means "not visible in the abstract or snippets retrieved", which is weaker than "absent from the paper".

## Verdict on novelty (a)

Novelty (a) survives only in its narrow, integrated form. The core mechanism, rendering real captured 3D faces to virtual viewpoints and scoring AU detectors against pose, is established prior art: FERA 2017 rendered BP4D to nine poses, Tőser et al. (2016) used 3D augmentation for pose-robust AU detection, BU-3DFE multi-view work rendered 35 viewpoints a decade earlier, and 300W-LP and Masi et al. (2016) profiled real 2D faces into new poses. Camera digital twins with calibrated sensor models exist (ISETCam soft prototyping; Blender replicas of multi-camera metrology rigs), as does a task-level sim-to-real gap metric for camera simulation (Instance Performance Difference). Meta's codec-avatar work already renders dome-captured faces through a specific device's camera geometry to supervise face tracking. No hit combined measured behavioural-rig geometry, dense dynamic real head captures, calibrated sensor degradation, and a reported residual real-versus-rendered gap for AU detection. Claim the integration and gap-reporting discipline, not view synthesis.

## 1. Rendering captured faces to virtual cameras for face analysis evaluation; rig digital twins; virtual camera placement

### 1a. Rendered real 3D faces evaluated against viewpoint (closest prior art)

- Valstar, Sánchez-Lozano, Cohn, Jeni, Goecke, Pantic (2017). FERA 2017 - Addressing Head Pose in the Third Facial Expression Recognition and Analysis Challenge. IEEE FG 2017. https://arxiv.org/abs/1702.04174
  Renders BP4D 3D captures to 9 virtual views (pitch -40/-20/0, yaw -40/0/40) and benchmarks AU occurrence and intensity per view. Uses canonical virtual poses, not a measured physical rig; no real-versus-rendered gap visible in retrieved material (UNVERIFIED against full text).
- Tőser, Jeni, Lőrincz, Cohn (2016). Deep Learning for Facial Action Unit Detection Under Large Head Poses. ECCV 2016 Workshops. https://link.springer.com/chapter/10.1007/978-3-319-49409-8_29
  3D-augments BP4D video to synthesize head poses, then trains and tests AU detectors across pose. Same group and method family the paper must cite as precedent.
- Jeni, Cohn, Kanade (2017). Dense 3D face alignment from 2D video for real-time use. Image and Vision Computing 58. https://www.sciencedirect.com/science/article/abs/pii/S0262885616300877 (FG 2015 version: https://doi.org/10.1109/fg.2015.7163142)
  Enabling technology for the 3D augmentation pipeline above; landmarks invariant across roughly 60 degrees.
- Ertugrul, Jeni, Cohn (2018). FACSCaps: Pose-independent facial action coding with capsules. CVPR Workshops 2018. https://doi.org/10.1109/CVPRW.2018.00287
  Multi-view AU detection on the FERA 2017 rendered views; evaluates generalisation to unseen rendered views.
- Niinuma, Ertugrul, Cohn, Jeni (2021; authors UNVERIFIED). Systematic Evaluation of Design Choices for Deep Facial Action Coding Across Pose. Frontiers in Computer Science. https://frontiersin.org/articles/10.3389/fcomp.2021.636094/full
  Uses the rendered-pose protocol to compare architecture and alignment choices; rendered views treated as the evaluation substrate.
- Ertugrul, Jeni, Cohn (2019). D-PAttNet: Dynamic Patch-Attentive Deep Network for Action Unit Detection. Frontiers in Computer Science. https://pmc.ncbi.nlm.nih.gov/articles/PMC6953909/
  States that AU detection degrades seriously once head orientation exceeds 15 to 20 degrees; useful anchor for the occupancy-table motivation.
- Moore and Bowden (2011) and Zheng et al. (year UNVERIFIED). Multi-view facial expression recognition on BU-3DFE rendered to 35 viewpoints (up to ±45 yaw, ±30 pitch). Cited via: Neural network-based ensemble approach for multi-view facial expression recognition (2025). PLOS One. https://pmc.ncbi.nlm.nih.gov/articles/PMC11922251/ ; rendered-view figure: https://researchgate.net/figure/Multi-view-rendered-faces-of-a-subject-from-BU3DFE-P1-35-viewpoints_fig1_303922177
  Establishes that rendering real 3D scans to a grid of virtual cameras to test expression recognition is over a decade old.
- Zhu, Liu, Lei, Li (2019; author list UNVERIFIED). Face Alignment in Full Pose Range: A 3D Total Solution. IEEE TPAMI. https://arxiv.org/pdf/1804.01005 ; dataset: https://www.tensorflow.org/datasets/catalog/the300w_lp
  "Face profiling" synthesizes 61,225 large-pose views from real 2D photos via a 3DMM; models are tested on real AFLW2000-3D, so a synthetic-train/real-test gap is implicitly measured.
- Masi, Tran, Hassner, Leksut, Medioni (2016). Do We Really Need to Collect Millions of Faces for Effective Face Recognition? ECCV 2016. https://link.springer.com/chapter/10.1007/978-3-319-46454-1_35
  Renders real face photos to unseen 3D viewpoints for pose augmentation; evaluation on real benchmarks.
- Kuhnke and Ostermann (2019; authors UNVERIFIED). Deep Head Pose Estimation Using Synthetic Images and Partial Adversarial Domain Adaptation. ICCV 2019. https://openaccess.thecvf.com/content_ICCV_2019/papers/Kuhnke_Deep_Head_Pose_Estimation_Using_Synthetic_Images_and_Partial_Adversarial_ICCV_2019_paper.pdf
  Uses SynHead (10 real head scans rendered through 70 head-motion tracks) and measures the synthetic-to-real domain gap on Biwi.
- Wood et al. (2021). Fake It Till You Make It: Face analysis in the wild using synthetic data alone. ICCV 2021. https://openaccess.thecvf.com/content/ICCV2021/papers/Wood_Fake_It_Till_You_Make_It_Face_Analysis_in_the_ICCV_2021_paper.pdf
  Procedural (not captured) faces; explicitly quantifies the synthetic-to-real gap on real landmark benchmarks. Different substrate, same gap-reporting logic.
- Namba, Sato, Yoshikawa (2021). Viewpoint Robustness of Automated Facial Action Unit Detection Systems. Applied Sciences 11(23):11171. https://doi.org/10.3390/app112311171
  Empirical alternative to rendering: real photographs at 0/15/30/45 degrees; OpenFace declines with angle, FaceReader drops at 45, Py-Feat flat. Shows the question can be answered without rendering for posed expressions.
- Sato et al. (2023; authors UNVERIFIED). Development of the RIKEN database for dynamic facial expressions with multiple angles. Scientific Reports. https://www.nature.com/articles/s41598-023-49209-8 ; follow-up: Multiview Benchmark of Action Unit Detection with the RIKEN Facial Expression Database (2025). https://www.researchgate.net/publication/397408847_Multiview_Benchmark_of_Action_Unit_Detection_with_the_RIKEN_Facial_Expression_Database
  Real multi-angle camera recordings with AU annotation; the natural real-data comparator for any rendered-view benchmark.

### 1b. Rendering captured faces through a specific device's camera geometry

- Bai et al. (2024; authors UNVERIFIED). Universal Facial Encoding of Codec Avatars from VR Headsets. ACM TOG / SIGGRAPH 2024. https://arxiv.org/abs/2407.13038
  Dome-captured avatars are rendered to headset camera views to create ground-truth encodings for face tracking from head-mounted cameras. This is rendering real captures through measured device geometry, the closest analogue to novelty (a), in the VR domain.
- Generative Head-Mounted Camera Captures for Photorealistic Avatars (2025; authors UNVERIFIED). https://arxiv.org/html/2507.05620v1
  Generates synthetic head-mounted-camera images conditioned on avatar state from dome captures; addresses the dome-to-headset domain gap directly.
- Martinez et al. (2024; authors UNVERIFIED). Codec Avatar Studio: Paired Human Captures for Complete, Driveable, and Generalizable Avatars. NeurIPS 2024 Datasets and Benchmarks. https://proceedings.neurips.cc/paper_files/paper/2024/file/9712b78386cebdc3db7f1a48c2d20edb-Paper-Datasets_and_Benchmarks_Track.pdf ; data: https://github.com/facebookresearch/ava-256
  Ava-256: 256 subjects, 80 dome cameras at 7.5 fps (1024x667), paired with headset captures. Confirms the dataset exists and its frame rate is low for conversational dynamics.
- Disney Research (year and authors UNVERIFIED). Real-Time Multi-View Facial Capture with Synthetic Training. https://la.disneyresearch.com/wp-content/uploads/Real-Time-Multi-View-Facial-Capture-with-Synthetic-Training-Paper1.pdf
  Training data synthesized and conditioned on the actor, expected illumination, and the physical helmet rig. Rig-specific synthetic rendering for face capture is therefore precedented.
- Kirschstein et al. (2023). NeRSemble: Multi-view Radiance Field Reconstruction of Human Heads. ACM TOG. https://arxiv.org/abs/2305.03027 ; https://tobias-kirschstein.github.io/nersemble/
  16 cameras, 7.1 MP, 73 fps, 220+ subjects including speech and head motion; the best-suited substrate for conversational re-rendering. No downstream detector evaluation in the paper.
- Pan et al. (2023; authors UNVERIFIED). RenderMe-360. NeurIPS 2023 Datasets and Benchmarks. https://arxiv.org/abs/2305.13353
  Benchmarks cover novel view, novel expression, hair, talking head; no landmark or AU detector evaluation across views found.
- Wuu et al. (2022; authors UNVERIFIED). Multiface: A Dataset for Neural Face Rendering. https://github.com/facebookresearch/multiface
  13 identities, 40 to 160 views, 2048x1334, with tracked meshes and calibration. No detector-vs-view evaluation found.

### 1c. Camera digital twins with calibrated sensor simulation

- Liu, Lian, Farrell, Wandell (2019). Soft Prototyping Camera Designs for Car Detection Based on a Convolutional Neural Network. arXiv / ICCV Workshops. https://arxiv.org/pdf/1910.10916 ; toolbox: https://github.com/ISET/isetcam/wiki
  Physically based scene-to-sensor simulation (pixel size, colour filters, ISP) feeding a CNN to evaluate camera design choices. The "camera digital twin for a vision task" idea in full.
- Liu et al. (2023; authors UNVERIFIED). Using simulation to quantify the performance of automotive perception systems. https://arxiv.org/html/2303.00983
  Extends the above with simulation-versus-real validation.
- Chen and Negrut (2024). Instance Performance Difference: A Metric to Measure the Sim-To-Real Gap in Camera Simulation. https://arxiv.org/abs/2411.07375
  Pairs synthetic and real instances and compares per-instance perception performance; a ready-made definition for the "residual sim-to-real gap" the paper wants to report.
- TaCOS: Task-Specific Camera Optimization with Simulation (2024; authors UNVERIFIED). https://arxiv.org/pdf/2404.11031
  Optimises camera parameters in simulation for a downstream task.
- Neural Network Generalization: The impact of camera parameters (2019; authors UNVERIFIED). https://ar5iv.labs.arxiv.org/html/1912.03604
  Sensor-parameter sweeps in simulation affecting CNN generalisation.
- Authors UNVERIFIED (2023). Developing digital twins of multi-camera metrology systems in Blender. Measurement Science and Technology. https://iopscience.iop.org/article/10.1088/1361-6501/acc59e
  Replica multi-camera configurations built in Blender with matching count, pose, focal length, and sensor size; validated against physical measurement scenarios. Metrology, not faces, but it is a "rig digital twin" paper.
- Leveraging Synthetic Data for Generalizable and Fair Facial Action Unit Detection (2024; authors UNVERIFIED). https://arxiv.org/abs/2403.10737
  Transfers real AU configurations onto Unreal-rendered avatars; synthetic-to-real AU gap discussed (a 6 to 7 percent gap figure appeared in snippets but its attribution to this paper versus arXiv 1910.10323 is UNVERIFIED).
- Pain in 3D: Generating Controllable Synthetic Faces for Automated Pain Assessment (2025; authors UNVERIFIED). https://arxiv.org/pdf/2509.16727
  Controllable synthetic faces with AU-level control for pain detectors.

### 1d. Virtual camera placement in markerless motion capture and biomechanics

- Authors UNVERIFIED (2025/2026). Optimizing camera placement in multi-view markerless motion capture: a validation study against gold-standard kinematics for static and dynamic tasks. https://pmc.ncbi.nlm.nih.gov/articles/PMC13378133/
  Physical camera-pair sweeps (about 45 degree separation optimal) validated against marker-based kinematics; notes that no tool predicts per-view keypoint reliability. Empirical, not rendered.
- Walker et al. (2025; year UNVERIFIED). The Effect of Camera Configuration on Multi-Camera Markerless Motion Capture for Biomechanical Analysis. SSRN preprint. https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6545764
  18/12/6-camera Theia3D configurations compared physically.
- Rahimian and Kearney (2015; authors UNVERIFIED). Optimal camera placement for motion capture systems in the presence of dynamic occlusion. ACM VRST 2015. https://dl.acm.org/doi/10.1145/2821592.2821596
  Simulation-based placement optimisation for marker-based capture.
- Simulation-based evaluation of camera placement for robotic motion capture (2026; authors UNVERIFIED). Production Engineering. https://link.springer.com/article/10.1007/s11740-026-01437-3
  Notes absence of a unified simulation framework for camera and marker placement.
- Theia3D systematic review (2025; authors UNVERIFIED). https://www.sciencedirect.com/science/article/pii/S0933365725002672
  No rendered-volumetric-capture camera-placement study surfaced; placement studies in this field are physical.

Finding for angle 1: no paper found that renders dense real dynamic head captures through the measured geometry of a behavioural rig with calibrated sensor degradation and reports a residual real-versus-rendered AU gap. Every component exists separately.

## 2. Physical phantoms for face-capture validation

- Authors UNVERIFIED (2010). Precision and accuracy of the 3dMD photogrammetric system in craniomaxillofacial application. Journal of Cranio-Maxillofacial Surgery. https://pubmed.ncbi.nlm.nih.gov/20485043/
  Mannequin head; mean global error 0.2 mm (0.1 to 0.5); neither head nor camera position affected error. Static geometry only.
- Authors UNVERIFIED (2021). Accuracy of 3-dimensional stereophotogrammetry: Comparison of the 3dMD and Bellus3D facial scanning systems with one another and with direct anthropometry. AJODO. https://pubmed.ncbi.nlm.nih.gov/34814981/
  Static anthropometric validation.
- Gibelli et al. (2018; authors UNVERIFIED). Are Portable Stereophotogrammetric Devices Reliable in Facial Imaging? A Validation Study of VECTRA H1. https://pubmed.ncbi.nlm.nih.gov/29458028/ ; related: Validation of the Vectra H1 portable 3D photogrammetry system. https://www.sciencedirect.com/science/article/abs/pii/S0901502717316065
  Mannequin repeatability; TEM 0.3 to 2.0 mm across devices.
- Authors UNVERIFIED (2023). Accuracy and Reliability of 3D Imaging for Facial Movement Evaluation: Validation of the VECTRA H1. Plastic and Reconstructive Surgery Global Open. https://pubmed.ncbi.nlm.nih.gov/36845862/
  Validates expression-displacement measures (smile, snarl) against calipers on humans holding expressions; not FACS AUs, not under head motion.
- Authors UNVERIFIED (2026). Digital vs. Direct Anthropometry with MetiSmile 3D Face Scanner: A Validation and Reliability Study on a Mannequin Model. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12821616/
  Recent mannequin-based validation; static.
- Authors UNVERIFIED (2024). Reliability and validity of handheld structured light scanners and a static stereophotogrammetry system in facial three-dimensional surface imaging. Scientific Reports. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11001849/
  Static comparison.
- Authors UNVERIFIED (2022). Facing the FACS: Using AI to Evaluate and Control Facial Action Units in Humanoid Robot Face Development. Frontiers in Robotics and AI. https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2022.887645/full
  Uses automatic AU detection to score a FACS-actuated robot face. Direction is reversed (detector validates robot), but it shows a FACS-actuated head exists that could serve as a dynamic phantom.
- Hu and Lipson (2024; authors UNVERIFIED). Human-robot facial coexpression. Science Robotics. https://www.science.org/doi/10.1126/scirobotics.adi4724
  Robot face driven from landmarks; landmark-level, not AU-level, ground truth.
- Authors UNVERIFIED (2020). Facially expressive humanoid robotic face. HardwareX. https://pmc.ncbi.nlm.nih.gov/articles/PMC9041256/
  Low-cost silicone (EcoFlex 00-30) face with 12 servos; an affordable actuated phantom design.
- Authors UNVERIFIED (2024). Facial Expression Realization of Humanoid Robot Head and Strain-Based Anthropomorphic Evaluation of Robot Facial Expressions. Biomimetics. https://pmc.ncbi.nlm.nih.gov/articles/PMC10967709/
  Strain sensors on robot and human skin as an expression ground truth; not FACS.
- Authors UNVERIFIED (2018). Towards Head Motion Compensation Using Multi-Scale Convolutional Neural Networks. https://arxiv.org/pdf/1807.03651
  Robot rotates a head phantom through ±20 degrees yaw/pitch/roll with optical-tracker ground truth; pose-only phantom protocol.

Finding for angle 2: phantoms give sub-millimetre static geometry ground truth and pose ground truth under controlled motion. No phantom found that supplies FACS-coded AU intensities under natural head motion; robot faces provide actuator commands, not validated AU intensities. The paper's premise should be narrowed from "ground truth is unobtainable" to "AU-level ground truth under natural head motion is unobtainable with current phantoms", and it should cite the robot-face work as a partial alternative.

## 3. Concurrent validity of automatic AU detection in unscripted conversation

- Girard, Cohn, Jeni, Sayette, De la Torre (2015). Spontaneous facial expression in unscripted social interactions can be measured automatically. Behavior Research Methods 47(4):1136-1147. https://pubmed.ncbi.nlm.nih.gov/25488104/ ; preprint: https://sites.pitt.edu/~jeffcohn/biblio/Revision1_Submitted.pdf
  The baseline study; handles pose, speech, occlusion but pose is a nuisance factor, not a stratification variable.
- Cohn and Sayette (2010). Spontaneous facial expression in a small group can be automatically measured: An initial demonstration. Behavior Research Methods 42. https://link.springer.com/article/10.3758/BRM.42.4.1079
  Earlier demonstration on the same paradigm.
- Girard, Chu, Jeni, Cohn, De la Torre, Sayette (2017). Sayette Group Formation Task (GFT) Spontaneous Facial Expression Database. IEEE FG 2017. https://pmc.ncbi.nlm.nih.gov/articles/PMC5876025/ ; PDF: https://www.ri.cmu.edu/pub_files/2017/5/fg17_gft.pdf
  172,800 frames, 96 participants, FACS occurrence and intensity, with baselines. The natural dataset for a pose-stratified validity analysis; none found published.
- Ertugrul et al. (2019). AFAR: A Deep Learning Based Tool for Automated Facial Affect Recognition. IEEE FG 2019. https://pubmed.ncbi.nlm.nih.gov/31762712/
  Toolbox trained on GFT/BP4D; relevant as a comparator.
- Namba, Sato, Osumi, Shimokawa (2021). Assessing Automated Facial Action Unit Detection Systems for Analyzing Cross-Domain Facial Expression Databases. Sensors 21(12):4222. https://www.mdpi.com/1424-8220/21/12/4222
  FaceReader vs OpenFace vs AFAR against FACS on posed and dynamic databases; AU12/AU14 confusions; not conversational, not pose-stratified.
- Namba, Sato, Yoshikawa (2021). Viewpoint Robustness of Automated Facial Action Unit Detection Systems. Applied Sciences 11(23):11171. https://doi.org/10.3390/app112311171
  Only study found that stratifies AU detector accuracy by viewing angle; posed static photos, not conversation.
- Cheong et al. (2023). Py-Feat: Python Facial Expression Analysis Toolbox. Affective Science. https://arxiv.org/pdf/2104.03509 ; https://link.springer.com/article/10.1007/s42761-023-00191-4
  Manual FACS coding of rotated test images; AU performance decreases with rotation, with large drops at 45 degrees for AUs 9, 12, 17, 26.
- Authors UNVERIFIED (2023). Electromyographic Validation of Spontaneous Facial Mimicry Detection Using Automated Facial Action Coding. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10675524/
  OpenFace, Py-Feat, FaceReader AU12 against facial EMG during spontaneous mimicry; automated coding less sensitive than EMG.
- Dupré, Krumhuber, Küster, McKeown (2020; authors UNVERIFIED). A performance comparison of eight commercially available automatic classifiers for facial affect recognition. PLOS One. https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0231968
  Emotion-label accuracy 48 to 62 percent; not AU-level.
- Authors UNVERIFIED (2023). A Critique of Automated Approaches to Code Facial Expressions: What Do Researchers Need to Know? Affective Science. https://link.springer.com/article/10.1007/s42761-023-00195-0
  Review of validity concerns including non-idealised conditions.
- Baltrušaitis et al. (2018). OpenFace 2.0: Facial Behavior Analysis Toolkit. IEEE FG 2018. https://dl.acm.org/doi/10.1109/FG.2018.00019 ; OpenFace 3.0 (2025): https://arxiv.org/html/2506.02891v1
  Tool references.

Finding for angle 3: after eight searches, no study was found that reports concurrent validity against manual FACS in unscripted conversation stratified by head pose. The pose-stratified work (Namba 2021; Py-Feat) uses posed static images. This supports the paper's gap claim, with the caveat that absence in search is not absence in the literature.

## 4. Machine-vision synchronization verification practice

- Basler AG. Scheduled Action Commands. Product documentation. https://docs.baslerweb.com/scheduled-action-commands ; GigE Vision 2.0 for Multi-Camera Systems. https://www.baslerweb.com/en/learning/multi-camera-systems-gige-vision-2-0/ ; Multi-camera white paper PDF. https://assets-ctf.baslerweb.com/dg51pdwahxgw/2uJZ0zs5jf5fQjhN6oOs7U/be0edb3de81e40cf6b823ae45d18969a/BAS1601_White_Paper_Multi_Camera_applications__EN.pdf
  States scheduled action commands execute "within a few microseconds of each other" on PTP-synchronised cameras; no measured jitter distribution reported.
- Teledyne Vision Solutions (FLIR). Using the Action Command Feature. https://www.teledynevisionsolutions.com/support/support-center/application-note/iis/using-the-action-command-feature/ ; Configuring Synchronized Capture with Multiple Cameras (TAN2016008). https://www.teledynevisionsolutions.com/support/support-center/application-note/iis/configuring-synchronized-capture-with-multiple-cameras/
  Defines synchronised capture as "within microseconds"; configuration, not certification.
- Allied Vision. IEEE 1588 Precision Time Protocol in Prosilica GT, GC, Manta, and Mako G cameras. Application note. https://ftp.stemmer-imaging.com/webdavs/docmanager/66823-Allied-Vision---PTP-IEEE1588-Application-Note.pdf
  Vendor PTP guidance.
- LUCID Vision Labs. App Note: Multi Camera Synchronization using PTP and Scheduled Action Commands. https://support.thinklucid.com/app-note-multi-camera-synchronization-using-ptp-and-scheduled-action-commands/ ; Precision Time Protocol. https://support.thinklucid.com/knowledgebase/precision-time-protocol-ptp/
  Nanosecond-scheduled triggers; accuracy described qualitatively.
- The Imaging Source. GigE Vision Action Commands and IEEE 1588 Precision Time Protocol. https://www.theimagingsource.com/en-us/support/video-platform/gige-vision-action-commands-and-ieee-1588-precision-time-protocol/
  Vendor tutorial.
- Balluff / MATRIX VISION. Synchronizing camera timestamps. Technical documentation. https://assets.balluff.com/documents/DRF_957344_AA_000/UseCases_section_Synchronizing_Timestamps.html
  States the GenICam SFNC timestamp is a camera-individual timer with vendor-specific increment and implementation-dependent accuracy unless PTP is used. Supports the paper's argument that timestamps need external certification.
- Vision Systems Design (authors and year UNVERIFIED). System performance: Exposing jitter and latency myths in Camera Link and GigE Vision systems. https://www.vision-systems.com/home/article/16737772/system-performance-exposing-jitter-and-latency-myths-in-camera-link-and-gige-vision-systems
  Oscilloscope measurements from hardware trigger to host event; reports latency and jitter separately (worst-case 2.7 ms GigE at 64 fps, 1.2 ms Camera Link at 100 fps). Jitter is explicitly separated from offset here, but host-side.
- Elementary ML. A Guide to Triggering in Machine Vision Systems. https://www.elementaryml.com/blog/the-complete-guide-to-machine-vision-triggering-for-high-speed-image-acquisition
  Recommends oscilloscope with infinite persistence on exposure-active output to quantify jitter.
- EMVA. EMVA Standard 1288 Release 3.0 and Linear 4.0. https://www.emva.org/wp-content/uploads/EMVA1288-3.0.pdf ; https://corp.dxomark.com/wp-content/uploads/2026/06/EMVA1288Linear_4.0Release.pdf ; overview: https://www.emva.org/standards-technology/emva-1288/
  Scope is sensitivity, noise, dark current, nonuniformity, spectral response. Trigger jitter appears only as a measurement nuisance to avoid, not as a reported camera characteristic. Confirms no standard timing specification exists for the paper to point to.
- Authors UNVERIFIED (2025). RocSync: Millisecond-Accurate Temporal Synchronization for Heterogeneous Camera Systems. https://arxiv.org/html/2511.14948 ; https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12900090/
  LED binary counter (100 ms) plus 1 ms LED arc with ArUco marker yields per-frame exposure timestamps; an optical cross-check independent of camera clocks.
- Authors UNVERIFIED (2024). Subframe-Level Synchronization in Multi-Camera System Using Time-Calibrated Video. https://pmc.ncbi.nlm.nih.gov/articles/PMC11548676/
  Embedded time-calibration signal used to remap camera-local timestamps to a global clock.
- Authors UNVERIFIED (2021). Sub-Frame Evaluation of Frame Synchronization for Camera Network Using Linearly Oscillating Light Spot. https://www.researchgate.net/publication/354581259_Sub-Frame_Evaluation_of_Frame_Synchronization_for_Camera_Network_Using_Linearly_Oscillating_Light_Spot
  Optical sub-frame sync evaluation.
- Tschopp et al. (2020; authors UNVERIFIED). VersaVIS: An Open Versatile Multi-Camera Visual-Inertial Sensor Suite. https://arxiv.org/pdf/1912.02469
  Reports camera-camera, camera-IMU, and host translation sync accuracy separately, all under 1 ms.
- Authors UNVERIFIED (2026). Upgrade of the Trigger and Data Acquisition System for Continuous Imaging and Multi-Camera Operation in CYGNO. https://arxiv.org/pdf/2603.15878
  Physics DAQ validates inter-camera timing by comparing frame timestamps across cameras.

Finding for angle 4: vendors quote "microseconds" without distributions; oscilloscope strobe measurement is the standard practice and does separate latency from jitter; optical LED methods give clock-independent checks. No source was found that certifies trigger jitter by first-differencing pairwise camera timestamps across matched triggers. Novelty (c) is a modest methodological contribution, best framed as a software-only complement to the scope method, with the Vision Systems Design and VersaVIS reports cited as the latency/jitter separation precedent.

## 5. Existing tools (GitHub, Zenodo)

- smidm. flashvideosynchronization. GitHub. https://github.com/smidm/flashvideosynchronization
  Sub-millisecond offline multi-video sync from camera flashes; estimates offset, clock drift, and rolling-shutter row time separately. Closest existing tool to a timestamp-based sync certifier.
- google-research. libsoftwaresync. GitHub. https://github.com/google-research/libsoftwaresync
  Wireless software sync of smartphone cameras; timestamp-matching logic.
- dattalab-6-cam. multicamera_acquisition. GitHub. https://github.com/dattalab-6-cam/multicamera_acquisition
  Arduino-triggered Basler/FLIR/Azure Kinect acquisition; logs trigger edges to triggerdata.csv with microsecond microcontroller time and per-camera metadata with line status for post hoc frame alignment. Does alignment, not jitter certification.
- ksseverson57. campy. GitHub. https://github.com/ksseverson57/campy
  Multi-camera Basler streaming with real-time GPU (NVENC HEVC) compression and debayering.
- Pfrommer. spinnaker_synchronized_camera_driver (ROS 2). https://docs.ros.org/en/rolling/p/spinnaker_synchronized_camera_driver/
  Assigns identical header timestamps to frames from the same sync pulse; hides rather than measures residual jitter.
- Intel RealSense. Multi Camera HW Sync Questions, librealsense issue 2637. https://github.com/IntelRealSense/librealsense/issues/2637
  Discussion of displaying per-frame timestamp drift.
- TadasBaltrusaitis. OpenFace Output Format wiki. https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format
  Confidence and success columns used ad hoc for screening. Examples of thresholds in papers: landmarks with confidence below 0.30 masked (https://arxiv.org/pdf/2603.17767); sessions excluded when worst confidence below 0.7 for more than 30 percent of frames (attribution UNVERIFIED, appeared alongside https://arxiv.org/pdf/2201.02223); 40 degree head-pose cut-off for gaze proxy (https://arxiv.org/pdf/2409.00664, UNVERIFIED).
- Zenodo: no multi-camera sync-verification or head-pose screening package surfaced in two searches.

Finding for angle 5: no published head-pose occupancy table or screening script for face-to-face conversation was found, so novelty (b) stands as a reported artefact, though the computation is trivial and should be framed as a reference table rather than a method. Sync tools estimate offset and drift; none reports trigger jitter as a certified quantity.

## 6. Bandwidth budgeting and per-session focus verification

- Authors UNVERIFIED (2024). Parallel Lossless Compression of Raw Bayer Images on FPGA-Based High-Speed Camera. Sensors 24(20):6632. https://pmc.ncbi.nlm.nih.gov/articles/PMC11510722/
  Explicit rationale for compressing raw Bayer before demosaicing to avoid threefold data expansion; demosaic deferred to the client. The cleanest citation for deferred demosaicing as a bandwidth strategy.
- Authors UNVERIFIED (2017). Camera-Aware Multi-Resolution Analysis (CAMRA) for Raw Sensor Data Compression. https://arxiv.org/pdf/1709.08739
  Raw-domain compression rationale.
- Severson et al. campy (see section 5). https://github.com/ksseverson57/campy
  Real-time GPU compression chosen because raw multi-camera streams exceed disk bandwidth; documents the opposite design choice (compress now) for the same budget problem.
- LUCID Vision Labs. App Note: Bandwidth sharing in multi-camera systems. https://support.thinklucid.com/app-note-bandwidth-sharing-in-multi-camera-systems/
  Vendor bandwidth-budget guidance for GigE multi-camera rigs.
- basler/pypylon issue 535. Synchronous Multi-Camera System; Bandwidth Problem. https://github.com/basler/pypylon/issues/535
  Practitioner evidence of the bandwidth ceiling.
- Authors UNVERIFIED (2022). Megapixel camera arrays enable high-resolution animal tracking in multiwell plates. Communications Biology. https://www.nature.com/articles/s42003-022-03206-1
  Six Basler acA4024 cameras at 25 fps; a behavioural rig with an explicit throughput constraint.
- Authors UNVERIFIED (2020). SnakeStrike: A Low-Cost Open-Source High-Speed Multi-Camera Motion Capture System. Frontiers in Behavioral Neuroscience. https://www.frontiersin.org/journals/behavioral-neuroscience/articles/10.3389/fnbeh.2020.00116/full
  Resolution-versus-frame-rate trade-offs for Basler cameras.
- Authors UNVERIFIED (2023/2025). PiRATeMC: high-throughput video recording of 60 animals in operant chambers. https://pmc.ncbi.nlm.nih.gov/articles/PMC13098297/ ; Pi USB Cam. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9522465/
  Low-cost behavioural acquisition with explicit bitrate and frame-rate settings.
- Luxem et al. (2022; authors UNVERIFIED). Open-Source Tools for Behavioral Video Analysis: Setup, Methods, and Development. https://www.researchgate.net/publication/359786371_Open-Source_Tools_for_Behavioral_Video_Analysis_Setup_Methods_and_Development
  Review listing acquisition systems (campy, Bonsai).
- Authors UNVERIFIED (2026). Quantifying and Improving Stereo Camera Calibration Robustness: An Outlier-Aware Algorithm for Digital Twin Data Acquisition. https://pmc.ncbi.nlm.nih.gov/articles/PMC13413186/
  Uses Laplacian-variance sharpness, checkerboard coverage, and reprojection statistics as per-image quality gates for calibration. Closest precedent for a quantitative per-session focus check in a multi-camera rig.
- OpenCV. Autofocus using OpenCV: A Comparative Study of Focus Measures for Sharpness Assessment. https://opencv.org/blog/autofocus-using-opencv-a-comparative-study-of-focus-measures-for-sharpness-assessment/
  Laplacian, Tenengrad, Sobel-variance comparison; practical reference for the focus metric.
- Roboflow. Camera Focus in Computer Vision: A Guide. https://blog.roboflow.com/computer-vision-camera-focus-guide/
  Practitioner guidance on automated focus monitoring.

Finding for angle 6: deferred demosaicing and raw-Bayer bandwidth arguments are citable from compression and vendor literature; behavioural-rig papers document throughput constraints but not a budgeting method. No behavioural or scientific imaging protocol mandating a per-session focus verification was found; the calibration-QC paper above is the nearest precedent.

## Open-access PDF links to download

- https://arxiv.org/pdf/1702.04174 (FERA 2017)
- https://arxiv.org/pdf/1804.01005 (Face Alignment in Full Pose Range, 300W-LP face profiling)
- https://openaccess.thecvf.com/content/ICCV2021/papers/Wood_Fake_It_Till_You_Make_It_Face_Analysis_in_the_ICCV_2021_paper.pdf
- https://openaccess.thecvf.com/content_ICCV_2019/papers/Kuhnke_Deep_Head_Pose_Estimation_Using_Synthetic_Images_and_Partial_Adversarial_ICCV_2019_paper.pdf
- https://arxiv.org/pdf/1910.10916 (ISETCam soft prototyping)
- https://arxiv.org/pdf/2303.00983 (simulation to quantify automotive perception)
- https://arxiv.org/pdf/2411.07375 (Instance Performance Difference)
- https://arxiv.org/pdf/2404.11031 (TaCOS)
- https://arxiv.org/pdf/2407.13038 (Universal Facial Encoding of Codec Avatars)
- https://arxiv.org/pdf/2507.05620 (Generative HMC captures)
- https://proceedings.neurips.cc/paper_files/paper/2024/file/9712b78386cebdc3db7f1a48c2d20edb-Paper-Datasets_and_Benchmarks_Track.pdf (Codec Avatar Studio / Ava-256)
- https://arxiv.org/pdf/2305.03027 (NeRSemble)
- https://arxiv.org/pdf/2305.13353 (RenderMe-360)
- https://la.disneyresearch.com/wp-content/uploads/Real-Time-Multi-View-Facial-Capture-with-Synthetic-Training-Paper1.pdf
- https://arxiv.org/pdf/2403.10737 (synthetic data for AU detection)
- https://arxiv.org/pdf/2509.16727 (Pain in 3D)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC6953909/ (D-PAttNet)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC7274256/ (Unmasking the Devil in the Details)
- https://frontiersin.org/articles/10.3389/fcomp.2021.636094/full (design choices across pose)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC11922251/ (multi-view FER ensemble review, BU-3DFE rendered views)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC13378133/ (camera placement in markerless mocap)
- https://sites.pitt.edu/~jeffcohn/biblio/Revision1_Submitted.pdf (Girard et al. 2015 preprint)
- https://www.ri.cmu.edu/pub_files/2017/5/fg17_gft.pdf (GFT database)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC5876025/ (GFT database, PMC)
- https://www.mdpi.com/1424-8220/21/12/4222 (Namba et al. 2021 Sensors)
- https://www.mdpi.com/2076-3417/11/23/11171 (Namba et al. 2021 Applied Sciences, viewpoint robustness)
- https://www.nature.com/articles/s41598-023-49209-8 (RIKEN multi-angle database)
- https://arxiv.org/pdf/2104.03509 (Py-Feat)
- https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10675524/ (EMG validation of automated FACS)
- https://journals.plos.org/plosone/article/file?type=printable&id=10.1371%2Fjournal.pone.0231968 (eight classifiers comparison)
- https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2022.887645/full (Facing the FACS)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC9041256/ (HardwareX robotic face)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC10967709/ (strain-based robot expression evaluation)
- https://arxiv.org/pdf/1807.03651 (robot-rotated head phantom)
- https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12821616/ (MetiSmile mannequin validation)
- https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11001849/ (handheld scanners vs stereophotogrammetry)
- https://www.emva.org/wp-content/uploads/EMVA1288-3.0.pdf
- https://corp.dxomark.com/wp-content/uploads/2026/06/EMVA1288Linear_4.0Release.pdf
- https://ftp.stemmer-imaging.com/webdavs/docmanager/66823-Allied-Vision---PTP-IEEE1588-Application-Note.pdf
- https://assets-ctf.baslerweb.com/dg51pdwahxgw/2uJZ0zs5jf5fQjhN6oOs7U/be0edb3de81e40cf6b823ae45d18969a/BAS1601_White_Paper_Multi_Camera_applications__EN.pdf
- https://machinevisionstore.com/content/downloads/basler/gige-multi-camera-synchronization.pdf
- https://arxiv.org/pdf/2511.14948 (RocSync)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC11548676/ (subframe-level synchronization)
- https://arxiv.org/pdf/1912.02469 (VersaVIS)
- https://arxiv.org/pdf/2603.15878 (CYGNO DAQ)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC11510722/ (raw Bayer FPGA compression)
- https://arxiv.org/pdf/1709.08739 (CAMRA)
- https://www.nature.com/articles/s42003-022-03206-1 (megapixel camera arrays)
- https://www.frontiersin.org/journals/behavioral-neuroscience/articles/10.3389/fnbeh.2020.00116/full (SnakeStrike)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC13098297/ (PiRATeMC)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC13413186/ (calibration QC with sharpness gates)
