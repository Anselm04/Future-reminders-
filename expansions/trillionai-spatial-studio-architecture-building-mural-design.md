# TrillionAI Spatial Studio — Architecture, Building & Mural Design

**Status:** Approved concept; deferred for later engineering  
**Placement:** Integrated premium capability within **AppForge Plus**  
**Product decision:** Do not create a separate standalone SaaS product  
**Priority gate:** Do not begin implementation until TrillionAI Identity, TestLab and Audit priorities are completed.

## Vision

Build one unified spatial-design engine that supports professional architectural design and large-scale mural/spatial artwork. Customers should be able to move from concept and 2D plans to 3D/spatial previews, collaboration, documentation and production outputs within one AppForge Plus workflow.

The two workspaces share the same underlying project, geometry, asset, rendering, collaboration and export infrastructure.

## Workspace A — Architecture & Building Studio

- 2D floor plans, elevations and dimensioned layouts.
- 3D building, interior and exterior modelling.
- Architectural components such as walls, windows, doors, roofs and configurable building elements.
- Materials, finishes, lighting and presentation-quality visualisation.
- Walkthroughs and client review.
- Quantity and material estimation, with assumptions and confidence clearly identified.
- Project documentation and export workflows.

**Boundary:** This is a design and visualisation capability, not a substitute for licensed architectural, structural, engineering, consent or building-code review. Any compliance-related output must be clearly identified as assistance requiring qualified professional verification.

## Workspace B — Mural & Spatial Art Studio

- Create artwork against real wall dimensions and building elevations.
- Import and preserve user-supplied drawings, photographs and original artwork.
- Place artwork across façades, walls, corners, columns and curved surfaces.
- Preview designs at scale in 3D and, where supported, AR/VR headsets.
- Divide large murals into printable, paintable or installable sections.
- Prepare stencils, templates, print files, CNC relief and fabrication outputs where supported.
- Preserve source artwork and provide version history; AI must not silently redesign or overwrite an artist's original work.

## Shared platform capabilities

1. **AI Design Assistant:** Generate concepts and perform explicitly requested edits while preserving source assets and documenting changes.
2. **Spatial capture and measurement:** Import scans, photographs and measured dimensions; identify uncertainty and require validation before fabrication.
3. **Reality Preview:** Position and inspect designs at real-world scale using supported AR/VR devices and compatible workflows.
4. **Shared 2D/3D geometry:** Reusable project model for architecture, surfaces, artwork and fabricated components.
5. **Materials and cost estimation:** Quantities and estimates with transparent assumptions; no unverified promises of exact pricing.
6. **Collaboration:** Client review, comments, permissions, approvals and version history.
7. **Production/export pipeline:** Validated outputs for print, CNC, stencils and fabrication, with machine-specific CAM/post-processing handled only when the target equipment is known.
8. **TestLab qualification:** Automated validation of dimensions, geometry, file integrity, export reproducibility and production constraints.

## AppForge Plus integration

- Ship as an integrated premium capability inside AppForge Plus, sharing TrillionAI Identity, subscriptions/entitlements, metered usage, storage, AI services and project governance.
- Do not establish a separate product identity, billing platform or duplicated account system.
- Use transparent metered limits for expensive rendering, AI generation, storage and large-model processing. No unlimited-usage promises.
- Integrate with TrillionAI Manager and Universal Connect where useful, subject to existing ecosystem architecture and approval controls.

## Engineering direction (not yet selected or committed)

- Flutter for cross-platform application experience.
- Node.js/TypeScript backend services.
- Evaluate a specialised WebGL/WebGPU viewport for interactive 3D.
- Evaluate suitable parametric CAD/geometry and organic mesh workflows rather than writing an industrial CAD engine from scratch.
- Evaluate AR/VR interoperability and headset support against actual device capabilities.
- Assess licensing, private-document requirements, API access, export rights, hosting costs and commercial-use restrictions before adopting any third-party CAD/CAM engine or service.
- Keep large geometry and rendering workloads metered, queued and resource-bounded.

## Delivery sequence

1. Complete current Identity → TestLab → Audit priorities.
2. Audit existing AppForge capabilities and ecosystem components to avoid duplication.
3. Produce a product brief, workflows, technical feasibility study and licensing/cost assessment.
4. Prototype shared project geometry and the two workspaces.
5. Validate spatial preview and real-world measurement workflows on supported devices.
6. Build production/export pipelines and qualify them through TestLab.
7. Release as an AppForge Plus capability only after security, reliability, cost controls and acceptance criteria pass.

## Commercial opportunity

Potential customer groups include architects, building designers, interior designers, mural artists, creative studios, signwriters, construction businesses, CNC/fabrication shops, property developers and public-art organisations.

Potential monetisation is through AppForge Plus entitlements plus clearly metered rendering, AI generation, storage and processing. Pricing must be validated against actual infrastructure costs and customer demand before launch.

## Guiding principle

**Design once, deploy everywhere:** one project environment for buildings, interiors, public art, murals and selected physical fabrication outputs.

This is a deferred roadmap initiative, not authorisation for immediate implementation, paid services, purchases or live deployment.
