# Dataset: FHWA NGSIM Lankershim Boulevard (June 16, 2005)

Source: https://data.transportation.gov/Automobiles/Next-Generation-Simulation-NGSIM-Vehicle-Trajector/8ect-6jqj/data

Official description: https://www.fhwa.dot.gov/publications/research/operations/07029/index.cfm

Data dictionary (Table 36): https://ops.fhwa.dot.gov/publications/fhwahop08054/fhwahop08054.pdf

Original archive: https://data.transportation.gov/api/views/8ect-6jqj/files/ab1e1876-7f87-4312-a358-a88f3593be13?download=true

US DOT catalogue lists public access. Attribute FHWA / US DOT in publications. The raw files are public research observations, not fabricated traffic.

The 177 MB compressed archive contains the original 1,607,319-row vehicle trajectory CSV and nested supporting signal, detector, CAD and image archives. The full original was downloaded and inspected. The supplied cache includes a 796,692-row exact-column spatial extract of all intersection-2 records and nearby pre/post-intersection records from the original CSV. A track index was added by splitting each reused vehicle ID on observation gaps greater than two seconds. This is an explicit heuristic, not a ground-truth trajectory identifier. The cache also contains the unchanged original signal monitor RSM088-061605.txt, signal sheet int088.pdf and SHA-256 provenance manifest.

Columns used: vehicle_id, frame_id, global_time (milliseconds UTC), local_x/local_y (feet), v_vel (ft/s), lane_id, int_id, section_id, direction, movement and derived track. Direction 1/2/3/4 corresponds to east/north/west/south; movement 1/2/3 corresponds to through/left/right. The analysis retains only through vehicles with visible approach detections. Video coverage on side approaches is incomplete.

## Automatic and manual retrieval

The first notebook code cell downloads the original archive if the cached files are missing, then extracts and caches the relevant records and original signal files. A local cache makes subsequent runs fast. For a manual alternative, visit the source portal, open Attachments, download Lankershim-Boulevard-LosAngeles-CA.zip and place it in data/raw/ under that exact filename. Do not unpack the nested archive manually. Run the notebook from its repository root.

The downloadable project includes the compact cached extract, not the 177 MB archive. GitHub should exclude data/raw/ (see .gitignore); a clean clone reconstructs it. Do not use any unrelated or synthetic dataset as a substitute.
