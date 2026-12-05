VIDEO GENERATION PIPELINE
=========================

ORIGINAL DOCUMENT - https://docs.google.com/document/d/1mYeOWbU-HK35aBE8wPzlmxEm9wGRDBTcqSTq_3EKHAg/edit?tab=t.0#heading=h.s6i2ucgv106r

Master SOP & Technical Blueprint
--------------------------------

**Version:** 1.0**Status:** Initial architecture and operating specification**Execution model:** Local-first**Primary interface:** Local web dashboard**Secondary interface:** CLI**Primary repository:** thakurlakshay2/videoGeneration-Pipeline**Video source repository:** thakurlakshay2/codingBug404

1\. Vision and Objective
========================

Build a modular, reusable, end-to-end automated video production system capable of producing high-quality, cinematic, technically accurate educational videos.

The system must support multiple content categories, including:

*   Data Structures and Algorithms (DSA)
    
*   Core Computer Science
    
*   System Design and High-Level Design
    
*   Frontend Development
    
*   CSS and UI concepts
    
*   Other categories added in the future
    

The pipeline should automate research, scripting, creative direction, 3D scene generation, voiceover generation, sound effects, quality inspection, documentation and performance tracking.

It must remain modular. Each stage should be independently executable, replaceable, configurable and improvable without requiring a complete pipeline rewrite.

Core principles
---------------

1.  Quality over production speed.
    
2.  Storytelling before visuals.
    
3.  Procedural, code-generated 3D as the default visual approach.
    
4.  Cinematic camera direction and composition.
    
5.  Technical accuracy supported by credible research.
    
6.  Reusable assets and components to reduce generation time and cost.
    
7.  Human approval at important creative decision points.
    
8.  Reproducible projects that can be regenerated later.
    
9.  No unnecessary cloud infrastructure.
    
10.  No forced visual template across unrelated topics.
    

2\. System Architecture
=======================

The system has three main parts.

2.1 Central pipeline repository
-------------------------------

Repository: videoGeneration-Pipeline

This contains the reusable production system:

*   Local dashboard
    
*   CLI
    
*   Workflow orchestrator
    
*   Research engine
    
*   Script and storytelling engine
    
*   Creative direction engine
    
*   Remotion and Three.js visual engine
    
*   Procedural 3D asset library
    
*   Voiceover engine
    
*   SFX engine
    
*   Optional music handling
    
*   Video quality engine
    
*   Platform intelligence engine
    
*   Google Sheets integration
    
*   Configuration management
    
*   Logging, versioning and testing
    
*   Documentation and SOPs
    

This repository contains reusable infrastructure, not individual finished videos.

2.2 Video source repository
---------------------------

Repository: codingBug404

This contains the source code and project documentation for individual videos.

Organise projects by category and topic:

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   codingBug404/  ├── DSA/  │   ├── Binary-Search/  │   └── Graph-Traversal/  ├── Core-CS/  │   └── CAP-Theorem/  ├── System-Design/  │   └── URL-Shortener/  ├── Frontend/  │   └── CSS-Flexbox/  └── README.md   `

Each topic must be independently reproducible.

A project should retain:

*   Research and source references
    
*   Approved script
    
*   Creative direction and storyboard
    
*   Scene and camera source code
    
*   Visual assets and required snapshots
    
*   Configuration and timing information
    
*   Voiceover source and output
    
*   SFX selections and timing metadata
    
*   Optional music configuration
    
*   Render settings
    
*   Quality reports
    
*   Platform posting documents
    
*   Pipeline version and dependency information
    

Generated MP4 files and large media outputs remain local and should not be pushed to GitHub.

2.3 Local workspace
-------------------

The dashboard and CLI operate on a local workspace.

Suggested structure:

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   VideoWorkspace/  ├── projects/  │   ├── DSA/  │   ├── Core-CS/  │   ├── System-Design/  │   └── Frontend/  ├── shared-assets/  │   ├── sfx/  │   ├── fonts/  │   ├── 3d-assets/  │   └── textures/  ├── exports/  ├── reports/  ├── cache/  ├── logs/  └── config/   `

The exact directory names can be adjusted during implementation.

Large reusable audio assets should remain outside Git. The central repository stores their metadata, indexing system and selection logic.

3\. User Interface and Execution
================================

3.1 Local web dashboard
-----------------------

The dashboard is the primary interface.

It should run locally and be accessible through a browser.

No cloud hosting, cloud rendering or deployment functionality is required in the initial version.

The dashboard should provide:

*   Create and manage video projects
    
*   Select content category
    
*   Configure audience and language
    
*   Enter topic and context
    
*   Review research
    
*   Review alternative hooks and scripts
    
*   Approve narration
    
*   Review visual direction and storyboards
    
*   Preview scenes and renders
    
*   Monitor generation progress
    
*   Regenerate individual components
    
*   Review quality reports
    
*   Access exports and posting documents
    
*   View project history and status
    

It should support both document-based and dashboard-based approvals.

3.2 CLI
-------

A single CLI must provide access to the same underlying pipeline engine.

Illustrative commands:

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pipeline new  pipeline research  pipeline script  pipeline approve-script  pipeline creative  pipeline approve-creative  pipeline generate  pipeline regenerate voiceover  pipeline regenerate sfx  pipeline render  pipeline quality  pipeline export  pipeline status   `

The dashboard and CLI must not implement separate production logic.

Both must interact with the same project state, configuration and workflow engine.

4\. Project Creation and Configuration
======================================

Every new video begins with explicit user input.

The user selects the category. The pipeline must not automatically assign one.

The user provides the topic and any optional context.

4.1 Configurable project properties
-----------------------------------

Every project should support:

*   Category
    
*   Topic
    
*   Target audience
    
*   Language
    
*   Narration style
    
*   Tone and emotion
    
*   Desired duration
    
*   Aspect ratio
    
*   Resolution
    
*   Frame rate
    
*   Visual style
    
*   Lighting and colour direction
    
*   Voice provider and voice ID
    
*   Voice settings
    
*   SFX requirements
    
*   Music preference
    
*   Platform targets
    

4.2 Default audience profile
----------------------------

Retain the original SOP defaults:

*   Audience: 15–25-year-old Indian viewers
    
*   Interests: coding, placements and technology
    
*   Language: Hinglish
    
*   Script: Roman Hindi
    
*   Tone: conversational, engaging and technically accurate
    
*   Storytelling: relatable examples, strong hooks and retention-focused pacing
    

These are defaults, not restrictions.

Each video can override them.

4.3 Video duration
------------------

Do not hard-code every video to 60–80 seconds.

The pipeline should recommend a duration based on:

*   Topic complexity
    
*   Number of concepts
    
*   Story structure
    
*   Narration length
    
*   Visual explanation requirements
    
*   Retention considerations
    

The user approves the recommended duration with the script.

4.4 Rendering configuration
---------------------------

Initial content format:

*   Aspect ratio: vertical 9:16
    
*   Platform targets: Instagram Reels and YouTube Shorts
    
*   Configurable resolution, including 1080p and 4K
    
*   Configurable frame rate
    
*   Local rendering
    

16:9 may be added later. It is not part of the initial scope.

5\. End-to-End Production Workflow
==================================

The pipeline must follow this order.

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   PROJECT CREATION        |        v  RESEARCH        |        v  SCRIPT GENERATION        |        v  SCRIPT APPROVAL        |        v  CREATIVE DIRECTION        |        v  CREATIVE APPROVAL        |        v  VIDEO GENERATION        |        v  VOICEOVER GENERATION        |        v  SFX GENERATION        |        v  OPTIONAL MUSIC HANDLING        |        v  QUALITY INSPECTION        |        v  CORRECTIONS AND RE-INSPECTION        |        v  EXPORT AND DOCUMENTATION        |        v  MANUAL AUDIO EDITING / ASSEMBLY        |        v  MANUAL PUBLISHING        |        v  PERFORMANCE TRACKING   `

Every stage must be independently rerunnable.

The orchestrator should understand dependencies and avoid rerunning unaffected stages.

For example:

*   Changing SFX must not rerender the video.
    
*   Changing voiceover must not regenerate the visual scenes.
    
*   Changing a scene must not regenerate unrelated research.
    
*   Changing a hook or narration must invalidate affected script-dependent outputs.
    
*   Changing creative direction must invalidate the relevant visual outputs.
    

The system must maintain a record of what changed and which outputs need regeneration.

6\. Research Engine
===================

Research is the foundation of every video.

The pipeline must automatically research the selected topic using credible primary and secondary sources.

6.1 Research requirements
-------------------------

The research engine must:

1.  Identify the important concepts.
    
2.  Find authoritative explanations and documentation.
    
3.  Cross-check technical claims.
    
4.  Identify misconceptions and common mistakes.
    
5.  Find useful examples and analogies.
    
6.  Identify limitations and exceptions.
    
7.  Separate established facts from disputed interpretations.
    
8.  Preserve source URLs and references.
    
9.  Create a structured research document.
    

Prioritise:

*   Official documentation
    
*   Original research papers
    
*   Standards and specifications
    
*   Reputable technical publications
    
*   Credible educational resources
    

6.2 Research output
-------------------

Each project should contain:

research.md

Suggested sections:

*   Topic overview
    
*   Key concepts
    
*   Technical explanations
    
*   Examples and analogies
    
*   Common misconceptions
    
*   Important details
    
*   Verified claims
    
*   Uncertainties
    
*   Source references
    

The script must be derived from the research document.

A technical accuracy check should run before script approval.

The pipeline must not invent facts or present assumptions as established technical truth.

7\. Script and Storytelling Engine
==================================

Storytelling is a primary production requirement.

A technically correct video is not sufficient if the viewer loses interest.

7.1 Script approval process
---------------------------

The pipeline should produce:

*   Three alternative hooks
    
*   Recommended hook
    
*   Explanation of why it recommends that hook
    
*   Complete narration script
    
*   Story structure
    
*   Technical explanation
    
*   Relatable examples
    
*   CTA
    
*   Recommended duration
    
*   Beat-by-beat timing
    

The user selects the hook and approves the exact narration.

The approved script must not be silently rewritten during visual generation.

7.2 Story structure
-------------------

Use the following as a flexible narrative framework:

1.  Hook
    
2.  Setup
    
3.  Complication or curiosity
    
4.  Decision or explanation
    
5.  Payoff
    
6.  CTA
    

Not every topic requires an identical structure.

7.3 Writing principles
----------------------

*   Use concrete, relatable examples.
    
*   Explain real technical concepts.
    
*   Avoid generic jargon.
    
*   Keep narration natural and conversational.
    
*   Make the technical explanation understandable without making it inaccurate.
    
*   Avoid unnecessary introductions.
    
*   Create curiosity and maintain momentum.
    
*   Ensure every scene contributes to the explanation.
    

7.4 Single source of truth
--------------------------

Approved script and timing information must drive:

*   Narration
    
*   Scene beats
    
*   Subtitle text
    
*   Subtitle timing
    
*   SRT generation
    
*   Voiceover alignment
    
*   Scene transitions
    
*   Quality checks
    

Avoid maintaining unrelated timing values in multiple files.

The implementation should use structured project data rather than manually duplicating the same information.

8\. Creative Direction and Storyboarding
========================================

No video generation should begin before creative approval.

The creative engine interprets the approved script and proposes a visual approach.

8.1 Creative direction output
-----------------------------

For each project, generate:

*   Visual metaphor
    
*   Environment and world design
    
*   Scene-by-scene storyboard
    
*   Camera direction
    
*   Camera movement
    
*   Composition
    
*   Lighting
    
*   Colour palette
    
*   Colour grading
    
*   Animation direction
    
*   Object movement
    
*   Transitions
    
*   Emotional direction
    
*   Beat durations
    
*   Subtitle placement
    

The user reviews and approves this plan.

8.2 Visual philosophy
---------------------

The pipeline must be 3D-first, but not 3D-only.

It should support:

*   Procedural 3D scenes
    
*   2D motion graphics
    
*   Typography
    
*   Diagrams
    
*   Infographics
    
*   Canvas-based visual elements
    
*   Hybrid 2D/3D compositions
    

The creative direction decides which technique best explains the concept.

8.3 Procedural generation
-------------------------

Procedural, code-generated 3D visuals are the mandatory default.

AI-generated images and textures are optional and should only be used when they materially improve the result.

The system should favour reusable 3D objects, materials, lighting setups, camera rigs and scene components.

8.4 Visual identity
-------------------

Do not force every video into the same dark navy colour scheme.

Each topic should have a deliberate visual identity.

Colour, lighting and grading should communicate:

*   Emotion
    
*   Technical meaning
    
*   Progression
    
*   Contrast
    
*   Importance
    
*   Narrative payoff
    

The original semantic colour principles may be reused where useful, but the palette must remain configurable.

8.5 Cinematography
------------------

Camera direction is a first-class part of the creative system.

Support:

*   Establishing shots
    
*   Close-ups
    
*   Wide shots
    
*   Tracking shots
    
*   Orbiting cameras
    
*   Push-ins and pull-backs
    
*   Camera transitions
    
*   Depth and perspective
    
*   Cinematic lighting
    
*   Controlled motion
    

Composition must account for vertical framing and subtitle safe areas.

Text and important objects must remain legible on mobile screens.

9\. Visual Generation Engine
============================

9.1 Primary technology
----------------------

The initial implementation should build on the existing visual direction discussed:

*   TypeScript
    
*   Remotion
    
*   Three.js
    
*   React Three Fiber
    
*   Remotion Three
    
*   Canvas-based textures where appropriate
    
*   Procedural geometry and materials
    

The exact dependency versions should be established in the implementation repository and pinned for reproducibility.

9.2 Responsibilities
--------------------

The visual engine should:

*   Read approved script and creative direction.
    
*   Generate the scene structure.
    
*   Build and position 3D objects.
    
*   Apply materials and lighting.
    
*   Execute camera animation.
    
*   Animate objects and data flows.
    
*   Render typography and overlays.
    
*   Generate subtitles from approved timing data.
    
*   Render the requested resolution and frame rate.
    

9.3 Reusable asset library
--------------------------

Build a reusable library for:

*   3D objects
    
*   Common environments
    
*   Materials
    
*   Lighting
    
*   Camera rigs
    
*   Particles
    
*   Trails and glows
    
*   Network visualisations
    
*   UI components
    
*   Typography
    
*   Motion and transition helpers
    

Assets should be configurable and composable.

Avoid copying large amounts of scene code between projects.

9.4 Existing visual direction
-----------------------------

The Internet Journey video is an important quality reference.

Its strengths should inform the engine:

*   Spatial storytelling
    
*   Distinct environments for different technical stages
    
*   Animated data packets
    
*   Camera movement between concepts
    
*   Cinematic lighting
    
*   3D objects with meaningful roles
    
*   2D overlays integrated with 3D
    
*   A visual payoff at the end
    

These are quality principles, not a mandatory template.

A CSS video, for example, may require a completely different visual world.

10\. Voiceover Engine
=====================

Voiceover is a separate production stage.

10.1 Default provider
---------------------

ElevenLabs is the default provider.

Configuration should support:

*   Voice ID
    
*   Model/provider
    
*   Language
    
*   Pronunciation
    
*   Emotion
    
*   Tone
    
*   Pacing
    
*   Delivery style
    
*   Stability and similarity settings where supported
    

The pipeline must be provider-independent.

10.2 Voiceover output
---------------------

Generate an independent voiceover audio file.

Maintain:

*   Approved narration text
    
*   Audio duration
    
*   Beat/section timing
    
*   Voice configuration
    
*   Generation metadata
    
*   Provider information
    

Support regeneration of the complete narration and, where technically possible, individual sections.

10.3 User-recorded narration
----------------------------

Support uploading a complete recording of the approved script.

The pipeline should:

*   Accept the recording.
    
*   Analyse pauses and speech timing.
    
*   Align narration with the approved script.
    
*   Map spoken sections to scene beats.
    
*   Produce timing metadata.
    
*   Report alignment problems.
    

The user's recording must not be replaced with synthetic narration unless requested.

11\. SFX Engine and Reusable Sound Library
==========================================

Sound effects are mandatory by default.

Music is not.

11.1 SFX generation
-------------------

The SFX engine reads the approved creative direction and scene timeline.

It identifies sound events such as:

*   Transitions
    
*   Object interactions
    
*   Impacts
    
*   Data movement
    
*   Mechanical actions
    
*   Notifications
    
*   Environmental sounds
    
*   Reveals and emphasis
    

It searches the existing library before generating anything new.

11.2 Local SFX library
----------------------

Actual audio files stay in a separate local asset directory.

The central repository contains:

*   Metadata schema
    
*   Search and selection logic
    
*   Indexing utilities
    
*   Generation tools
    
*   Validation logic
    
*   Library management tools
    

11.3 Asset metadata
-------------------

Every SFX asset should have:

*   Descriptive filename
    
*   Category and subcategory
    
*   Duration
    
*   File format
    
*   Description
    
*   Tags
    
*   Mood
    
*   Intensity
    
*   Character
    
*   Suitable usage scenarios
    
*   Source/provider
    
*   Licensing information
    
*   Review status
    

Example:

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   sfx/  ├── transitions/  ├── impacts/  ├── digital/  ├── mechanical/  ├── ambience/  ├── notifications/  └── environmental/   `

Use descriptive names rather than arbitrary generated filenames.

11.4 Library growth
-------------------

Initially, generate a useful collection of reusable SFX.

For each new video:

1.  Identify required sounds.
    
2.  Search the library.
    
3.  Select suitable sounds.
    
4.  Place them at precise timestamps.
    
5.  Generate only missing sounds.
    
6.  Review newly generated sounds.
    
7.  Add approved sounds to the reusable library.
    

Do not automatically add unreviewed or unsuitable sounds.

SFX must be exported independently and aligned to the video timeline.

12\. Music Handling
===================

Music is optional.

Default behaviour:

*   Do not generate music.
    
*   Do not use AI-generated music.
    
*   Allow the user to handle music manually.
    

If explicitly requested, the pipeline may support an independent music track supplied or selected by the user.

The output format must not force music into every project.

13\. Audio and Video Deliverables
=================================

The pipeline generates the visual video and separate audio assets.

Default outputs:

1.  Video MP4.
    
2.  Voiceover audio.
    
3.  SFX audio.
    

Optional:4. Music audio, only when explicitly requested.

The user will merge and edit these tracks manually.

The pipeline must not automatically combine them into a final mixed audio/video deliverable.

Audio files should be independently editable and aligned to the same project timeline.

14\. Visual Quality Engine
==========================

A dedicated quality engine is mandatory.

Its purpose is to inspect rendered output and produce actionable reports.

It must not automatically modify scenes or silently rerender them.

14.1 Automated checks
---------------------

Inspect:

*   Object clipping
    
*   Out-of-frame objects
    
*   Text legibility
    
*   Technical-label legibility
    
*   Subtitle safe areas
    
*   Text and object overlaps
    
*   Camera framing
    
*   Composition
    
*   Black frames
    
*   Frozen frames
    
*   Unexpected scene transitions
    
*   Timing problems
    
*   Resolution
    
*   Aspect ratio
    
*   Frame rate
    
*   Audio duration
    
*   Audio/video synchronisation where applicable
    

14.2 Visual review
------------------

Generate representative frame captures and contact sheets.

Inspect:

*   Important scene transitions
    
*   Key camera shots
    
*   Technical explanation frames
    
*   Text-heavy frames
    
*   Final payoff
    
*   Potentially problematic frames
    

Automated checks alone are insufficient to judge visual quality.

14.3 Quality report
-------------------

Every inspection should produce a report containing:

*   Issue description
    
*   Timestamp
    
*   Screenshot or representative frame
    
*   Severity
    
*   Affected scene
    
*   Suggested correction
    

Severity levels should be configurable.

14.4 Correction workflow
------------------------

The workflow is:

1.  Render.
    
2.  Inspect.
    
3.  Generate report.
    
4.  User reviews issues.
    
5.  User corrects manually or provides a targeted regeneration instruction.
    
6.  Regenerate affected components.
    
7.  Run quality inspection again.
    

No automatic scene corrections in the initial implementation.

15\. Platform Intelligence Engine
=================================

The pipeline must maintain current platform knowledge for Instagram Reels and YouTube Shorts.

Research should use:

*   Official Instagram and Meta creator guidance
    
*   Official YouTube and Creator Insider guidance
    
*   Credible industry research
    
*   Carefully evaluated creator experiments
    

Distinguish:

*   Confirmed platform guidance
    
*   Observed patterns
    
*   Research findings
    
*   Inferences and hypotheses
    

Do not present speculative algorithm tricks as confirmed facts.

15.1 Refresh cadence
--------------------

Refresh platform research every 10 videos.

For example:

*   Videos 1–9 use the current approved report.
    
*   Video 10 triggers a refresh.
    
*   Videos 11–19 use the refreshed report.
    
*   Video 20 triggers another refresh.
    

Significant platform announcements or changes can trigger an early refresh.

Each report should contain:

*   Research date
    
*   Source links
    
*   Platform-specific findings
    
*   Practical recommendations
    
*   Confirmed facts versus inference
    
*   Changes from the previous report
    

Save versioned reports locally and reference the applicable report in each video project.

16\. Publishing Documentation
=============================

The pipeline does not publish videos automatically.

The user manually edits/assembles the tracks and uploads to Instagram and YouTube Shorts.

The pipeline prepares two documents per project.

YouTube document
----------------

\[Topic Name\] - youtube post.md

Include:

*   Title
    
*   Description
    
*   Relevant tags
    
*   Hashtags
    
*   Pinned comment
    
*   Suggested comment
    
*   Relevant platform metadata
    
*   Other useful posting details
    

Instagram document
------------------

\[Topic Name\] - instagram post.md

Include:

*   Caption
    
*   Hashtags
    
*   Pinned comment
    
*   Suggested comment
    
*   Relevant platform metadata
    
*   Other useful posting details
    

The documents should be ready for manual use and should not contain invented engagement claims.

17\. Google Sheets Tracking and Analytics
=========================================

Google Sheets is the tracking destination.

The system should support project status tracking and performance analysis.

17.1 Production tracking
------------------------

Track:

*   Project name
    
*   Category
    
*   Topic
    
*   Research status
    
*   Script status
    
*   Creative approval
    
*   Generation status
    
*   Quality status
    
*   Export status
    
*   Publishing status
    
*   Platform links
    
*   Production dates
    

17.2 Performance tracking
-------------------------

Where officially supported, retrieve analytics automatically.

Track relevant metrics such as:

*   Views
    
*   Watch time
    
*   Average view duration
    
*   Retention
    
*   Likes
    
*   Comments
    
*   Shares
    
*   Saves, where available
    
*   Subscribers/followers gained
    
*   Other useful platform metrics
    

Respect platform API permissions, limitations and availability.

If automated retrieval is unavailable, support manual entry.

17.3 Feedback loop
------------------

Use analytics to improve future videos.

Compare results against the user's own recent videos rather than inventing universal benchmarks.

The original SOP's focus areas should remain important:

*   First three seconds
    
*   Muted viewing comprehension
    
*   Watch time
    
*   Shares and sends
    
*   Likes
    
*   Skip rate
    
*   Retention
    
*   Follower growth
    

Recommendations should be evidence-based and should not blindly optimise one metric at the expense of technical quality.

18\. Regeneration and Versioning
================================

Every project must be reproducible.

The system should record:

*   Pipeline version
    
*   Project configuration
    
*   Script version
    
*   Creative direction version
    
*   Asset versions
    
*   Dependency versions
    
*   Voice provider and settings
    
*   SFX selections
    
*   Render configuration
    
*   Generation timestamps
    
*   Quality reports
    

The user must be able to regenerate individual components.

Examples:

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pipeline regenerate voiceover  pipeline regenerate sfx  pipeline regenerate scene --scene-id scene-04  pipeline render  pipeline quality   `

Changing a component should invalidate only the outputs that depend on it.

Older projects must remain reproducible even after the central pipeline is updated.

Use pinned dependencies and project-level snapshots or versioned references for shared components.

19\. Logging, Errors and Recovery
=================================

Every stage must produce useful logs.

The system should record:

*   Start and end time
    
*   Input configuration
    
*   Output files
    
*   Errors
    
*   Warnings
    
*   Retry attempts
    
*   Provider/API failures
    
*   Generation costs where available
    
*   Stage status
    

Failed stages should be recoverable without restarting the entire workflow.

API keys and secrets must never be committed to Git.

Use local environment configuration and appropriate secret handling.

20\. Technical Architecture and Modularity
==========================================

The implementation should favour clear boundaries between modules.

Suggested logical modules:

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   pipeline/  ├── apps/  │   ├── dashboard/  │   └── cli/  ├── packages/  │   ├── orchestrator/  │   ├── project-manager/  │   ├── research-engine/  │   ├── script-engine/  │   ├── creative-engine/  │   ├── visual-engine/  │   ├── asset-library/  │   ├── voiceover-engine/  │   ├── sfx-engine/  │   ├── quality-engine/  │   ├── platform-intelligence/  │   ├── analytics/  │   └── shared/  ├── templates/  ├── configs/  ├── tests/  └── docs/   `

This is a proposed logical structure, not a requirement to use these exact folder names.

Use TypeScript as the primary language for orchestration, dashboard and Remotion/Three.js components.

Use Python where it provides a clear advantage for media analysis, audio processing or other specialised tasks.

Maintain one coherent user-facing CLI.

Avoid unnecessary duplication between TypeScript and Python implementations.

21\. Security and Local-First Requirements
==========================================

Initial system must:

*   Run locally.
    
*   Store project files locally.
    
*   Render locally.
    
*   Keep generated video outputs local.
    
*   Keep large SFX files outside Git.
    
*   Use external APIs only when required.
    
*   Protect API keys.
    
*   Avoid cloud-hosted processing.
    
*   Avoid automatic social media publishing.
    

Future cloud deployment may be considered after the local system is stable. It is explicitly outside the initial scope.

22\. Acceptance Criteria
========================

The pipeline is not considered complete merely because a demo video renders.

It must satisfy the following:

Project management
------------------

*   Create projects by category and topic.
    
*   Store projects in isolated folders.
    
*   Preserve reproducibility.
    
*   Support configurable defaults and project overrides.
    

Research and scripting
----------------------

*   Produce referenced research.
    
*   Cross-check technical claims.
    
*   Generate alternative hooks.
    
*   Generate a complete script.
    
*   Require user approval.
    

Creative direction
------------------

*   Produce a storyboard and camera plan.
    
*   Support topic-specific visual identity.
    
*   Require user approval before video generation.
    

Visual engine
-------------

*   Generate procedural 3D scenes.
    
*   Support 2D and hybrid visuals.
    
*   Support configurable 9:16 resolutions, including 4K.
    
*   Support reusable assets.
    
*   Render locally.
    

Audio
-----

*   Generate independent voiceover and SFX.
    
*   Support complete user-recorded narration.
    
*   Support optional manually supplied music.
    
*   Avoid automatic final mixing.
    

Quality
-------

*   Inspect visual and technical issues.
    
*   Produce timestamped reports and screenshots.
    
*   Allow targeted correction and reinspection.
    
*   Do not automatically modify scenes.
    

Publishing and analytics
------------------------

*   Produce Instagram and YouTube posting documents.
    
*   Do not publish automatically.
    
*   Track projects in Google Sheets.
    
*   Retrieve supported analytics or allow manual entry.
    

Reproducibility
---------------

*   Preserve project source and metadata.
    
*   Pin dependencies.
    
*   Track shared asset versions.
    
*   Support independent regeneration.
    

23\. Implementation Roadmap
===========================

Build the system incrementally. Do not attempt to implement every engine simultaneously.

Phase 1 — Foundation
--------------------

*   Repository structure
    
*   Local workspace
    
*   Project manager
    
*   Configuration system
    
*   CLI
    
*   Local dashboard foundation
    
*   Workflow state and logging
    

**Exit condition:** Create and manage a project locally through both interfaces.

Phase 2 — Research and scripting
--------------------------------

*   Research engine
    
*   Source management
    
*   Technical validation
    
*   Script generation
    
*   Hook alternatives
    
*   Approval workflow
    

**Exit condition:** A project can progress from topic to an approved, referenced script.

Phase 3 — Creative direction
----------------------------

*   Storyboard generation
    
*   Visual metaphor selection
    
*   Camera planning
    
*   Lighting and grading configuration
    
*   Scene timing
    
*   Creative approval interface
    

**Exit condition:** An approved creative specification exists before rendering.

Phase 4 — Visual generation
---------------------------

*   Remotion integration
    
*   Three.js scene engine
    
*   Procedural asset library
    
*   Camera system
    
*   Subtitle system
    
*   Configurable rendering
    
*   Project-specific scene generation
    

**Exit condition:** Generate a complete vertical video locally.

Phase 5 — Audio
---------------

*   ElevenLabs integration
    
*   User recording upload
    
*   Narration alignment
    
*   SFX library
    
*   SFX generation and placement
    
*   Optional music handling
    

**Exit condition:** Produce independent, timeline-aligned voiceover and SFX outputs.

Phase 6 — Quality engine
------------------------

*   Frame extraction
    
*   Automated visual checks
    
*   Technical checks
    
*   Contact sheets
    
*   Quality reports
    
*   Targeted regeneration workflow
    

**Exit condition:** Every render can be inspected and corrected through a repeatable process.

Phase 7 — Publishing and analytics
----------------------------------

*   YouTube posting documents
    
*   Instagram posting documents
    
*   Google Sheets integration
    
*   Official analytics integrations
    
*   Manual metric fallback
    
*   Platform intelligence refresh
    

**Exit condition:** Each project can be documented, manually published and tracked.

Phase 8 — Hardening
-------------------

*   Error recovery
    
*   Dependency pinning
    
*   Reproducibility tests
    
*   Cost and performance monitoring
    
*   Documentation
    
*   End-to-end acceptance testing
    

**Exit condition:** The pipeline can repeatedly produce videos without requiring manual engineering intervention at every stage.

24\. Operating Rules
====================

1.  Never skip script approval.
    
2.  Never skip creative approval.
    
3.  Never begin visual generation before both approvals.
    
4.  Never silently change approved narration.
    
5.  Never force one visual template onto every topic.
    
6.  Prefer reusable procedural assets.
    
7.  Search the SFX library before generating new sounds.
    
8.  Keep voiceover and SFX separate.
    
9.  Skip music unless explicitly requested.
    
10.  Never automatically publish.
    
11.  Never automatically fix visual issues without user approval.
    
12.  Never commit secrets or large generated media.
    
13.  Preserve project reproducibility.
    
14.  Use credible research and retain source references.
    
15.  Refresh platform intelligence every 10 videos, with early refresh for significant changes.
    
16.  Make every production stage independently rerunnable.
    
17.  Prefer targeted regeneration over full regeneration.
    
18.  Keep the dashboard and CLI connected to one shared engine.
    

25\. Definition of Success
==========================

The finished system should allow the user to:

1.  Open the local dashboard.
    
2.  Create a project and select a category.
    
3.  Enter a topic.
    
4.  Review credible research.
    
5.  Approve the script.
    
6.  Approve the visual direction.
    
7.  Generate a cinematic procedural 3D video.
    
8.  Generate or upload voiceover.
    
9.  Generate reusable, appropriately timed SFX.
    
10.  Inspect quality reports.
    
11.  Correct issues and regenerate only affected components.
    
12.  Export the video and separate audio tracks.
    
13.  Receive ready-to-use Instagram and YouTube posting documents.
    
14.  Manually assemble and publish the content.
    
15.  Track performance in Google Sheets.
    
16.  Use performance insights to improve subsequent videos.
    

The long-term goal is a reliable, modular production system where creative decisions remain under the user's control, while repetitive technical work is automated.

**This SOP is the master specification for implementation. Any deviation should be documented with its reason, expected benefit and impact on existing functionality.**
