---
title: "Every Pose That Fits: Registering Close-Range Partial Views"
collection: publications
category: conferences
permalink: /publication/2027-01-every-pose-that-fits
excerpt: 'We present an estimator that predicts the set of all poses at which a close-range partial view of an object fits its CAD model, rather than a single pose.'
date: 2027-01-25
venue: 'IEEE AIxVR 2027 (work-in-progress track)'
paperurl: 'https://arxiv.org/pdf/2612.23420'
citation: 'De Smijter, Elias and Detry, Renaud and De Vleeschouwer, Christophe. (2027). &quot;Every Pose That Fits: Registering Close-Range Partial Views.&quot; <i>IEEE AIxVR 2027 (work-in-progress track)</i>. arXiv:2612.23420.'
---
We present an estimator that predicts the set of all poses at which a close-range partial view of an object fits its CAD model, rather than a single pose. Such sets arise when extended reality (XR) headsets anchor virtual content by registering the model to their depth sensor's partial point cloud. Up close, beyond symmetries, which make only the orientation ambiguous, repeated structure can make the location ambiguous too. A flow matching model, trained with labels redrawn from the exact fits of each view, generates pose samples spread over this set, and a short point-to-plane fit makes each one precise. We also introduce a synthetic benchmark of sheet-like objects in which this set is known for every view. On held-out objects, 94% of our samples are valid registrations, against at most 65% for learned baselines and 48% for multi-start ICP, whose wider coverage comes from fits that sensor noise alone admits.
