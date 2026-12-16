# Graph Report - jedlik-tron-drive  (2026-12-12)

## Corpus Check
- Corpus is ~28,021 words - fits in a single context window. You may not need a graph.

## Summary
- 1215 nodes · 2036 edges · 130 communities (106 shown, 24 thin omitted)
- Extraction: 86% EXTRACTED · 13% INFERRED · 1% AMBIGUOUS · INFERRED: 265 edges (avg confidence: 0.82)
- Token cost: 1,810,753 input · 0 output

## Community Hubs (Navigation)
- Navigation & Menu UI
- Form & Input UI Components
- Build Tooling & Dev Dependencies
- Sidebar, Tooltip & Layout Primitives
- Runtime Libraries & Radix Dependencies
- Toast Hook & Reducer Logic
- App Shell & Page Composition
- Package Manifest & UI Dependencies
- Dialog, Calendar & Pagination UI
- e-POD Value Proposition Pitch
- Gallery Page & Image Asset Registry
- App TypeScript Configuration
- Tech Background Image Assets
- Navbar, Buttons & Contact Form
- Architecture & Repo Conventions
- EV Summit Speakers & Partners
- shadcn Components Configuration
- Radix Form & Label Components
- Command Palette Components
- Node TypeScript Configuration
- Carousel UI Component
- Alert UI Component
- e-POD Booth Presentation Photo
- Supabase Client & Generated Types
- e-POD Prototype Photo Collage
- e-POD Exhibition Display
- Unpainted e-POD Prototype Side View
- Chassis Prototype at AMS Incubator
- Workshop Bench-Test Rig
- Root TypeScript Configuration
- Repo Workflow & Tooling Constraints
- Booth Counter Product Presentation
- Two Delegates at Summit Booth
- Chart UI Components
- e-POD Booth Display Unit
- Chassis Under Construction
- Card UI Component
- Sheet UI Component
- Jedlik Logo Typography System
- FounderVox Press Composite
- e-POD Urban Deployment Use Cases
- LinkedIn Endorsement Thread
- Inbound Enquiry Email
- Mentors Page & Vehicle Reveal
- e-POD Nighttime Full View
- Trade Show Booth Crowd
- Validation Collage Page
- Exhibition Hall Showcase
- Enclosed EV Endorsement Post
- Purchase Intent Comment
- e-POD MVP & Feature Priorities
- Innovation & Compromise Post
- Media Coverage Page
- Chassis Workshop Build Stage
- Jedlik Team Exhibition Booth
- Tron Hero Banner Scene
- Drawer UI Component
- Navigation Menu UI Component
- Select UI Component
- Supabase Contact Form Backend
- Toast Provider & Theme Hooks
- EFU Prototype Vehicle Features
- Entrackr Press Hero Image
- Nasreen Team Portrait
- Prathiba Event Portrait
- Pre-Booking Video Thumbnail
- Raguram Professional Portrait
- Market Expansion Endorsement
- Collaboration Enquiry Email
- Co-Founder 1 Headshot
- e-POD Outdoor Night Photo
- e-POD Prototype Gallery Photo
- TN Summit Document Review
- npm Scripts & Tasks
- Jedlik Browser Favicon 32px
- Nishanth Team Portrait
- Placeholder SVG Graphic
- LinkedIn Comment Thread
- Europe & Cold-Winter Targeting
- Upcoming Generation Endorsement
- Founder Headshot Portrait
- Matrix Digital Rain Background
- EV Update Media Coverage
- Tailwind CSS Configuration
- Android Chrome 192px Icon
- Android Chrome 512px Icon
- Apple Touch Icon
- Jedlik Favicon 16px
- Global Startup Summit Badge
- Startuppedia Press Feature
- Shankar Circular Avatar Portrait
- Battery-as-a-Service Discussion
- Endorsement of Solving in India
- Be10x Positive Comment
- Resend Edge Function Imports
- Skyful Brand Logo
- Startup News Tamil Logo
- Unused react-router NotFound
- Akash Outdoor Portrait
- Mohan Outdoor Portrait
- Srikanthan Corporate Portrait
- Swathi Mentor Portrait
- GSAS Congratulatory Post
- Vishnu Team Portrait
- Co-Founder 2 Headshot
- Free Trial QR Code
- Sidebar Context & State
- Radix Collapsible & Sheet
- Harini Team Portrait
- Muthuram Studio Portrait
- Anna Incubator Logo
- Deno Edge Function Config
- clsx Utility
- date-fns Utility
- Radix Accordion Package
- Radix Checkbox Package
- Radix Dialog Package
- Radix Dropdown Menu Package
- Radix Hover Card Package
- Radix Navigation Menu Package
- Radix Popover Package
- Radix Switch Package
- Radix Toggle Group Package
- react-dom Runtime
- react-hook-form Runtime
- react-resizable-panels Runtime
- tailwind-merge Utility
- vaul Drawer Runtime

## God Nodes (most connected - your core abstractions)
1. `cn()` - 226 edges
2. `react` - 61 edges
3. `lucide-react` - 34 edges
4. `Button` - 20 edges
5. `compilerOptions` - 19 edges
6. `compilerOptions` - 14 edges
7. `class-variance-authority` - 12 edges
8. `Jedlik Motors Exhibition Booth Photo (e-POD)` - 10 edges
9. `e-POD Side View Gallery Photograph` - 10 edges
10. `Gallery Event Duo Photo` - 10 edges

## Surprising Connections (you probably didn't know these)
- `Robots.txt Allow-All Crawler Policy` --conceptually_related_to--> `index.html SPA Document Shell`  [INFERRED]
  public/robots.txt → index.html
- `AccordionItem` --calls--> `cn()`  [EXTRACTED]
  src/components/ui/accordion.tsx → src/lib/utils.ts
- `AccordionTrigger` --calls--> `cn()`  [EXTRACTED]
  src/components/ui/accordion.tsx → src/lib/utils.ts
- `AccordionContent` --calls--> `cn()`  [EXTRACTED]
  src/components/ui/accordion.tsx → src/lib/utils.ts
- `AlertDialogHeader()` --calls--> `cn()`  [EXTRACTED]
  src/components/ui/alert-dialog.tsx → src/lib/utils.ts

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Contact Form Message Delivery Flow** — claude_supabase_contact_form, claude_contact_messages_table, claude_send_contact_email_edge_function, claude_resend [EXTRACTED 1.00]
- **Lovable Edit Sync Workflow** — readme_lovable_project, readme_lovable_autocommit, readme_dev_workflow, readme_github_editing, readme_codespaces, readme_lovable_deployment, readme_custom_domain, claude_lovable_sync [INFERRED 0.85]
- **index.html Document Structure** — index_document_shell, index_page_metadata, index_font_links, index_favicon_icons, index_root_mount [EXTRACTED 1.00]
- **Akash portrait photograph composition (subject + background + headshot convention)** — public_akash_portrait_photograph, public_akash_team_member, public_akash_outdoor_greenery_background, public_akash_professional_headshot_convention [EXTRACTED 1.00]
- **Trade Show Attendance Context** — public_mano_mano, public_mano_exhibition_hall, public_mano_exhibitor_booth, public_mano_event_lanyard_badge, public_mano_industry_exhibition_event [INFERRED 0.75]
- **Jedlik Team Member Profile Photo Set** — public_nasreen_team_member_portrait, public_nasreen_employee_id_badge, public_nasreen_badge_name_text, public_nasreen_jedlik_branding [EXTRACTED 1.00]
- **Nishanth Headshot Scene Elements** — public_nishanth_person_nishanth, public_nishanth_new_york_hoodie_branding, public_nishanth_thumbs_up_gesture, public_nishanth_transit_station_setting [EXTRACTED 1.00]
- **Elements Composing the Raguram Portrait Scene** — public_raguram_raguram, public_raguram_office_interior_setting, public_raguram_indoor_plants_and_window_blinds, public_raguram_formal_business_attire [EXTRACTED 1.00]
- **Mentor Profile Photo Presentation Convention** — public_shankar_portrait, public_shankar_circular_avatar_mask, public_shankar_dark_neutral_square_backing, public_shankar_business_formal_attire, public_shankar_bokeh_office_backdrop [INFERRED 0.75]
- **Jedlik Motors mentors roster headshot assets** — public_swathi, public_swathi_swathi_thombarappu, public_swathi_mechanical_mentor_profile [INFERRED 0.75]
- **Team member profile photo asset for the R&D Operations entry** — public_vishnu, public_vishnu_vishnu, public_vishnu_portrait_composition [EXTRACTED 1.00]
- **Jedlik PWA Icon Brand Mark Composition** — public_android_chrome_192x192_icon, public_android_chrome_192x192_jedlik_wordmark, public_android_chrome_192x192_redefine_the_class_tagline [EXTRACTED 1.00]
- **Jedlik Brand Lockup as Rendered in Android Chrome Icon** — public_android_chrome_512x512_jedlik_wordmark, public_android_chrome_512x512_redefine_the_class_tagline, public_android_chrome_512x512_rounded_rectangle_keyline, public_android_chrome_512x512_monochrome_logo_variant [EXTRACTED 1.00]
- **Jedlik Apple Touch Icon Brand Elements** — public_apple_touch_icon, public_apple_touch_icon_jedlik_wordmark, public_apple_touch_icon_redefine_the_class_tagline, public_apple_touch_icon_ios_home_screen_brand_asset [EXTRACTED 1.00]
- **Jedlik favicon logo lockup** — public_favicon_16x16_jedlik_wordmark_badge, public_favicon_16x16_redefine_the_class_tagline, public_favicon_16x16_dark_background_canvas [EXTRACTED 1.00]
- **Jedlik Brand Lockup** — public_jedlik_logo_transparent_jedlik_wordmark, public_jedlik_logo_transparent_rounded_badge_frame, public_jedlik_logo_transparent_chevron_k_glyph, public_jedlik_logo_transparent_redefine_the_class_tagline, public_jedlik_logo_transparent_white_on_transparent_colorway [EXTRACTED 1.00]
- **Jedlik Lockup Typography System** — public_jedlik_logo_transparent_geometric_display_typeface, public_jedlik_logo_transparent_squarish_techno_tagline_typeface, public_jedlik_logo_transparent_chevron_k_glyph [INFERRED 0.75]
- **EFU Prototype Vehicle Exterior Feature Set** — public_media_efu_article_faceted_shell_body, public_media_efu_article_transparent_canopy_cockpit, public_media_efu_article_rear_light_bar, public_media_efu_article_alloy_wheels_disc_brakes [EXTRACTED 1.00]
- **Jedlik Press Product Presentation Set** — public_media_entrackr_article_jedlik_motors_brand, public_media_entrackr_article_epod_vehicle, public_media_entrackr_article_three_view_vehicle_render, public_media_entrackr_article_founder_portrait [INFERRED 0.85]
- **Jedlik Concept Vehicle Multi-View Presentation** — public_media_foundervox_article_jedlik_concept_vehicle, public_media_foundervox_article_vehicle_front_view, public_media_foundervox_article_vehicle_side_view, public_media_foundervox_article_vehicle_top_view [EXTRACTED 1.00]
- **Jedlik Brand Identity Block (logo, tagline, founder portrait)** — public_media_foundervox_article_jedlik_brand_logo, public_media_foundervox_article_redefine_the_class_tagline, public_media_foundervox_article_founder_portrait [INFERRED 0.85]
- **Startuppedia Article Header Composition** — public_media_startuppedia_article_founder_portrait, public_media_startuppedia_article_epod_prototype_roadside, public_media_startuppedia_article_startuppedia_logo [INFERRED 0.85]
- **Missing-Image Motif (crosshair + gradient fade + photo glyph + circle badge)** — public_placeholder_crossed_diagonals, public_placeholder_fade_gradient_strokes, public_placeholder_image_glyph, public_placeholder_soft_circle_badge [INFERRED 0.85]
- **Pre-Booking Thumbnail Composition** — public_pre_booking_video_thumb_pre_mvp_testing_message, public_pre_booking_video_thumb_coming_soon_to_your_streets, public_pre_booking_video_thumb_epod_vehicle_render, public_pre_booking_video_thumb_jedlik_logo_tagline, public_pre_booking_video_thumb_tron_neon_city_backdrop [EXTRACTED 1.00]
- **Fully Enclosed EV Two-Wheeler as Urban Mobility Endorsement** — public_validation_linkedin_1, public_validation_linkedin_1_e_pod_vehicle, public_validation_linkedin_1_urban_mobility, public_validation_linkedin_1_city_commuting, public_validation_linkedin_1_game_changer_claim [EXTRACTED 1.00]
- **Stakeholder Endorsement of the e-POD Concept on LinkedIn** — public_validation_linkedin_10_vamsi_gunduboyina, public_validation_linkedin_10_lasya123_4, public_validation_linkedin_10_r_ii_s_h_a_d, public_validation_linkedin_10_nikhilgangamkote, public_validation_linkedin_10_epod_vehicle_concept [INFERRED 0.85]
- **e-POD Urban Deployment Use Cases** — public_validation_linkedin_10_police_patrol_use_case, public_validation_linkedin_10_delivery_professional_use_case, public_validation_linkedin_10_micro_ambulance_use_case, public_validation_linkedin_10_epod_vehicle_concept [EXTRACTED 1.00]
- **LinkedIn post comment thread (poomariesakki + gautham.a.e)** — public_validation_linkedin_12_linkedin_comment_screenshot, public_validation_linkedin_12_poomariesakki_heart_comment, public_validation_linkedin_12_gautham_ae_amazing_comment [EXTRACTED 1.00]
- **Battery cost model discussion (LinkedIn validation comment)** — public_validation_linkedin_13_tatvacrm, public_validation_linkedin_13_battery_as_a_service, public_validation_linkedin_13_sticker_price_bundling, public_validation_linkedin_13_on_road_cost, public_validation_linkedin_13_daily_commuter [EXTRACTED 1.00]
- **External LinkedIn Validation Feedback on EV Product and Market Reach** — public_validation_linkin_14_ramcotex_comment, public_validation_linkin_14_delayed_ev_expectation, public_validation_linkin_14_metro_market_expansion, public_validation_linkin_14_target_metro_markets [EXTRACTED 1.00]
- **LinkedIn Purchase-Intent Validation Signal Group** — public_validation_linkedin_15_comment, public_validation_linkedin_15_purchase_intent, public_validation_linkedin_15_jedlik_motors_reply, public_validation_linkedin_15_engagement_metrics [INFERRED 0.75]
- **Community Endorsement of an India-Focused Problem-Solving Effort** — public_validation_linkin_16_linkedin_comment, public_validation_linkin_16_yogeshborhade2760, public_validation_linkin_16_india_problem_solving [INFERRED 0.75]
- **LinkedIn validation post: author, company affiliation, endorsement** — public_validation_linkedin_2_post, public_validation_linkedin_2_ravi_chandra_indurti, public_validation_linkedin_2_gsas_micro_systems_private_limited, public_validation_linkedin_2_congratulatory_endorsement [INFERRED 0.85]
- **e-POD Feature Priorities Raised in the LinkedIn Feedback** — public_validation_linkedin_3_air_conditioning_priority, public_validation_linkedin_3_roof_protection, public_validation_linkedin_3_accident_protection_role [INFERRED 0.75]
- **Third-Party Validation of e-POD Positioning** — public_validation_linkedin_4_linkedin_post, public_validation_linkedin_4_gopan_gopinath, public_validation_linkedin_4_e_pod, public_validation_linkedin_4_urban_mobility_tradeoff, public_validation_linkedin_4_innovation_through_questioned_compromise [INFERRED 0.85]
- **Price-driven market targeting for Europe and cold-winter countries** — public_validation_linkedin_6_price_is_key_for_product, public_validation_linkedin_6_europe_market, public_validation_linkedin_6_cold_winter_countries_market [EXTRACTED 1.00]
- **LinkedIn endorsement commenters validating the Jedlik Motors e-POD concept** — public_validation_linkedin_8_nitin_shrivastava, public_validation_linkedin_8_dnyanesh_ramesh_rahane, public_validation_linkedin_8_shashidar_rao_kp, public_validation_linkedin_8_traffic_congestion_pollution_free_claim, public_validation_linkedin_8_very_good_concept_need_of_the_hour_claim, public_validation_linkedin_8_great_innovation_market_by_storm_claim [EXTRACTED 1.00]
- **Public Launch-Awareness Evidence Chain (Entrackr coverage + inbound inquiry to info@jedlik.in)** — public_validation_mail_10_sagar, public_validation_mail_10_entrackr, public_validation_mail_10_info_jedlik_in, public_validation_mail_10_product_launch [INFERRED 0.85]
- **Contact Channel Lead Validation Flow** — public_validation_mail_9_email_screenshot, public_validation_mail_9_info_jedlik_in, public_validation_mail_9_collaboration_interest, public_validation_mail_9_contact_form_validation [INFERRED 0.75]
- **PCB Hardware Elements Visible in Photograph** — src_assets_circuit_board_bg_qfp_microcontroller_chip, src_assets_circuit_board_bg_surface_mount_components, src_assets_circuit_board_bg_through_hole_solder_pads, src_assets_circuit_board_bg_edge_connectors, src_assets_circuit_board_bg_copper_traces [EXTRACTED 1.00]
- **Code Monitor Background Composition** — src_assets_code_monitor_bg, src_assets_code_monitor_bg_syntax_highlighted_javascript_display, src_assets_code_monitor_bg_blurred_ide_side_pane, src_assets_code_monitor_bg_dark_navy_backdrop, src_assets_code_monitor_bg_shallow_depth_of_field [INFERRED 0.85]
- **e-POD Prototype Visible Components** — src_assets_epod_vehicle_unpainted_composite_body_shell, src_assets_epod_vehicle_clear_polycarbonate_canopy, src_assets_epod_vehicle_exposed_rear_suspension_and_hub_motor, src_assets_epod_vehicle_alloy_wheels, src_assets_epod_vehicle_red_rear_light_bar [INFERRED 0.85]
- **Prototype Documentation Photograph Set** — src_assets_epod_vehicle_three_view_photo_collage, src_assets_epod_vehicle_epod_prototype_vehicle, src_assets_epod_vehicle_prototype_build_stage, src_assets_epod_vehicle_outdoor_prototype_testing [INFERRED 0.85]
- **Founder Portrait Composition (subject, backdrop, foliage, seating)** — src_assets_founder_portrait_subject, src_assets_founder_glazed_window_backdrop, src_assets_founder_tropical_foliage, src_assets_founder_office_lounge_seating [INFERRED 0.85]
- **Free Trial Registration Access Flow (QR -> Permalink -> Form)** — src_assets_free_trial_qr_qr_code, src_assets_free_trial_qr_zoho_forms_permalink, src_assets_free_trial_qr_free_trial_registration_form [INFERRED 0.85]
- **Adjacent Startup Exhibitor Row at Global Startup Summit 2025** — src_assets_gallery_booth_presentation_global_startup_summit_2025, src_assets_gallery_booth_presentation_acme_india_medical_drones, src_assets_gallery_booth_presentation_value_exhibitor_booth, src_assets_gallery_booth_presentation_booth_numbering [EXTRACTED 1.00]
- **Jedlik Booth Environment (HVAC, Partitions, Kiosk Counter)** — src_assets_gallery_booth_presentation_exhibition_hall_hvac, src_assets_gallery_booth_presentation_exhibitor_partition_walls, src_assets_gallery_booth_presentation_laptop_kiosk_display, src_assets_gallery_booth_presentation_attendee_portrait [INFERRED 0.85]
- **Jedlik e-POD Pitch Stack on Booth Kiosk** — src_assets_gallery_booth_presentation, src_assets_gallery_booth_presentation_jedlik_epod_promotional_signage, src_assets_gallery_booth_presentation_jedlik_epod_vehicle_pitch [INFERRED 0.85]
- **Workshop Chassis Build Scene** — src_assets_gallery_chassis_workshop_tubular_chassis_frame, src_assets_gallery_chassis_workshop_steering_wheel_assembly, src_assets_gallery_chassis_workshop_road_wheel_tire, src_assets_gallery_chassis_workshop_alloy_wheel_rim [INFERRED 0.85]
- **e-POD Solution Positioning (Three Banner Pillars)** — src_assets_gallery_epod_display_safer_than_motorcycles, src_assets_gallery_epod_display_car_level_comfort, src_assets_gallery_epod_display_advanced_tech [EXTRACTED 1.00]
- **e-POD Exhibition Showcase Elements** — src_assets_gallery_epod_display_epod_vehicle, src_assets_gallery_epod_display_jedlik_brand_banner, src_assets_gallery_epod_display_booth_display_wall [INFERRED 0.85]
- **Visible e-POD Prototype Components in Gallery Photograph** — src_assets_gallery_epod_full_view_epod_prototype_vehicle, src_assets_gallery_epod_full_view_angular_faceted_bodywork, src_assets_gallery_epod_full_view_transparent_canopy_windscreen, src_assets_gallery_epod_full_view_exposed_rear_suspension, src_assets_gallery_epod_full_view_alloy_wheels, src_assets_gallery_epod_full_view_rear_red_light_bar [EXTRACTED 1.00]
- **e-POD Outdoor Photo Vehicle Feature Set** — src_assets_gallery_epod_outdoor_faceted_angular_bodywork, src_assets_gallery_epod_outdoor_glazed_cabin_canopy, src_assets_gallery_epod_outdoor_exposed_wheel_motor_hub, src_assets_gallery_epod_outdoor_lightweight_panel_construction [INFERRED 0.85]
- **e-POD Prototype Visible Design Elements** — src_assets_gallery_epod_prototype_epod_prototype_vehicle, src_assets_gallery_epod_prototype_boxy_faceted_body_shell, src_assets_gallery_epod_prototype_extended_front_hood_fairing, src_assets_gallery_epod_prototype_transparent_acrylic_windscreen, src_assets_gallery_epod_prototype_alloy_wheel_low_profile_tyre [EXTRACTED 1.00]
- **Visible Subsystems of the e-POD Prototype Vehicle** — src_assets_gallery_epod_side_view_faceted_body_shell, src_assets_gallery_epod_side_view_transparent_canopy, src_assets_gallery_epod_side_view_front_alloy_wheel, src_assets_gallery_epod_side_view_rear_wheel_suspension, src_assets_gallery_epod_side_view_driver_cabin, src_assets_gallery_epod_side_view_red_tail_light_bar [EXTRACTED 1.00]
- **EV Update Tamil Nadu Summit 2026 Panel Speakers** — src_assets_gallery_ev_summit_panel_raguram_sk, src_assets_gallery_ev_summit_panel_babu_ramachandran, src_assets_gallery_ev_summit_panel_p_arjunraj, src_assets_gallery_ev_summit_panel_vilas_tank, src_assets_gallery_ev_summit_panel_ashok_leyland, src_assets_gallery_ev_summit_panel_emote_electric [EXTRACTED 1.00]
- **Tamil Nadu EV Supply Chain Organizations Represented** — src_assets_gallery_ev_summit_panel_jedlik_motors, src_assets_gallery_ev_summit_panel_soorya_ev, src_assets_gallery_ev_summit_panel_induiv_semiconductor, src_assets_gallery_ev_summit_panel_aventose_energy, src_assets_gallery_ev_summit_panel_ashok_leyland, src_assets_gallery_ev_summit_panel_emote_electric [INFERRED 0.85]
- **Summit Partner Ecosystem (Knowledge, Govt, Supporting, Leak Protection, Session)** — src_assets_gallery_ev_summit_panel_caar_knowledge_partner, src_assets_gallery_ev_summit_panel_cosmo_leak_protection_partner, src_assets_gallery_ev_summit_panel_microchip_session_partner, src_assets_gallery_ev_summit_panel_sponsor_banner [EXTRACTED 1.00]
- **Jedlik Motors trade-show presence** — src_assets_gallery_event_booth_crowd_jedlik_booth, src_assets_gallery_event_booth_crowd_brand_banner, src_assets_gallery_event_booth_crowd_epod_vehicle, src_assets_gallery_event_booth_crowd_staff_engagement_desk, src_assets_gallery_event_booth_crowd_attendee_crowd [EXTRACTED 1.00]
- **Global Startup Summit Exhibition Presence** — src_assets_gallery_event_duo_global_startup_summit, src_assets_gallery_event_duo_acme_india_medical_drones_booth, src_assets_gallery_event_duo_momcard_booth, src_assets_gallery_event_duo_ai_india_media_signage, src_assets_gallery_event_duo_rollup_banner [INFERRED 0.85]
- **Exhibit Product Demonstration Setup (vehicle plus telemetry software)** — src_assets_gallery_event_duo_rover_display_vehicle, src_assets_gallery_event_duo_dashboard_software_ui, src_assets_gallery_event_duo_acme_india_medical_drones_booth [INFERRED 0.75]
- **Global Startup Summit 2025 IIT Madras Exhibitor Hall** — src_assets_gallery_event_vehicle_event_booth_display, src_assets_gallery_event_vehicle_acme_india_medical_drones, src_assets_gallery_event_vehicle_adjacent_exhibitor_banner, src_assets_gallery_event_vehicle_global_startup_summit_2025 [EXTRACTED 1.00]
- **Jedlik Booth Display Elements** — src_assets_gallery_event_vehicle_epod_vehicle, src_assets_gallery_event_vehicle_epod_specs_poster, src_assets_gallery_event_vehicle_product_demo_laptop, src_assets_gallery_event_vehicle_jedlik_motors_brand [EXTRACTED 1.00]
- **Jedlik Motors Trade Show Exhibit (booth, vehicle, signage, team)** — src_assets_gallery_team_booth_jedlik_booth, src_assets_gallery_team_booth_epod_vehicle_display, src_assets_gallery_team_booth_startups_zone_signage, src_assets_gallery_team_booth_team_members [INFERRED 0.85]
- **e-POD Chassis Prototype Subsystem Group** — src_assets_gallery_team_chassis_incubator_space_frame_chassis, src_assets_gallery_team_chassis_incubator_suspension_coilover, src_assets_gallery_team_chassis_incubator_alloy_wheel, src_assets_gallery_team_chassis_incubator_electric_motor, src_assets_gallery_team_chassis_incubator_battery_wiring [EXTRACTED 1.00]
- **e-POD Value Proposition Pillars** — src_assets_gallery_team_discussion_safer_than_motorcycles, src_assets_gallery_team_discussion_car_level_comfort, src_assets_gallery_team_discussion_advanced_tech, src_assets_gallery_team_discussion_epod_vehicle [EXTRACTED 1.00]
- **e-POD Feature Bundle (Comprehensiveness)** — src_assets_gallery_team_discussion_comprehensiveness, src_assets_gallery_team_discussion_pure_ev_drivetrain, src_assets_gallery_team_discussion_mobility_protection, src_assets_gallery_team_discussion_durability, src_assets_gallery_team_discussion_automatic_control [INFERRED 0.75]
- **Jedlik Exhibition Booth Exhibit Components** — src_assets_gallery_team_photo_jedlik_brand_banner, src_assets_gallery_team_photo_oval_jedlik_sign, src_assets_gallery_team_photo_laptop_showcase, src_assets_gallery_team_photo_epod_product_hero_image, src_assets_gallery_team_photo_black_display_counter [EXTRACTED 1.00]
- **Startup Summit Trade Show Exhibition Context** — src_assets_gallery_team_photo_global_startup_summit_banner, src_assets_gallery_team_photo_acme_india_medical_drones_sign, src_assets_gallery_team_photo_booth_number_a188, src_assets_gallery_team_photo_exhibition_hall_venue [EXTRACTED 1.00]
- **Cockpit and Driveline Assembly on the e-POD Space Frame** — src_assets_gallery_vehicle_chassis_tubular_space_frame, src_assets_gallery_vehicle_chassis_steering_wheel_and_instrument_cluster, src_assets_gallery_vehicle_chassis_rear_electric_drive_motor, src_assets_gallery_vehicle_chassis_front_wheel_hub_and_brake_caliper, src_assets_gallery_vehicle_chassis_low_tension_wiring_harness [INFERRED 0.85]
- **EV Prototype Build and Bench-Test Session** — src_assets_gallery_workshop_team_prototype_build_team, src_assets_gallery_workshop_team_ev_prototype_chassis, src_assets_gallery_workshop_team_steering_wheel_assembly, src_assets_gallery_workshop_team_motor_and_electrical_wiring [INFERRED 0.85]
- **Low-Cost Workshop Test Environment** — src_assets_gallery_workshop_team_corrugated_metal_workshop_shed, src_assets_gallery_workshop_team_kanban_sticky_note_board, src_assets_gallery_workshop_team_portable_air_cooler, src_assets_gallery_workshop_team_prototype_build_team [INFERRED 0.75]
- **Digital Rain Background Visual Composition** — src_assets_matrix_bg_digital_rain, src_assets_matrix_bg_cascading_glyph_columns, src_assets_matrix_bg_green_on_black_phosphor_palette, src_assets_matrix_bg_selective_focus_gradient [EXTRACTED 1.00]
- **Anna Incubator media-coverage thumbnail asset** — src_assets_media_anna_incubator_anna_incubator_logo, src_assets_media_anna_incubator_anna_incubator, src_assets_media_anna_incubator_amber_on_black_brand_scheme [INFERRED 0.75]
- **EV Update Media Brand Identity** — src_assets_media_ev_update_ev_update_media, src_assets_media_ev_update_ev_updatemedia_website, src_assets_media_ev_update_ev_plug_connector_wordmark, src_assets_media_ev_update_two_tone_blue_palette [EXTRACTED 1.00]
- **Skyful Visual Brand Identity System** — src_assets_media_skyful_s_monogram, src_assets_media_skyful_skyful_wordmark, src_assets_media_skyful_opportunities_tagline, src_assets_media_skyful_deep_purple_gold_palette [EXTRACTED 1.00]
- **Startup News Tamil Logo Composition** — src_assets_media_startup_news_tamil_startup_news_tamil, src_assets_media_startup_news_tamil_wordmark, src_assets_media_startup_news_tamil_rocket_icon, src_assets_media_startup_news_tamil_play_badge [EXTRACTED 1.00]
- **TN Summit document review moment** — src_assets_media_varun_tn_summit, src_assets_media_varun_tn_summit_tn_summit, src_assets_media_varun_tn_summit_official_document, src_assets_media_varun_tn_summit_senior_official, src_assets_media_varun_tn_summit_business_representative [EXTRACTED 1.00]
- **Jedlik Motors media coverage evidence chain** — src_assets_media_varun_tn_summit_media_coverage_page, src_assets_media_varun_tn_summit_linkedin_varun_rk_post, src_assets_media_varun_tn_summit [EXTRACTED 1.00]
- **Tron Hero Scene Composition** — src_assets_tron_hero_bg_epod_vehicle, src_assets_tron_hero_bg_cable_stayed_bridge, src_assets_tron_hero_bg_city_skyline, src_assets_tron_hero_bg_red_light_trails [INFERRED 0.85]

## Communities (130 total, 24 thin omitted)

### Community 0 - "Navigation & Menu UI"
Cohesion: 0.07
Nodes (47): Breadcrumb, BreadcrumbEllipsis(), BreadcrumbItem, BreadcrumbLink, BreadcrumbList, BreadcrumbPage, BreadcrumbSeparator(), ContextMenuCheckboxItem (+39 more)

### Community 1 - "Form & Input UI Components"
Cohesion: 0.07
Nodes (24): react, AccordionContent, AccordionItem, AccordionTrigger, Avatar, AvatarFallback, AvatarImage, Checkbox (+16 more)

### Community 2 - "Build Tooling & Dev Dependencies"
Cohesion: 0.07
Nodes (33): devDependencies, autoprefixer@^10.4.20, eslint@^9.9.0, @eslint/js@^9.9.0, eslint-plugin-react-hooks@^5.1.0-rc.0, eslint-plugin-react-refresh@^0.4.9, globals@^15.9.0, lovable-tagger@^1.1.7 (+25 more)

### Community 3 - "Sidebar, Tooltip & Layout Primitives"
Cohesion: 0.07
Nodes (28): Separator, SidebarContent, SidebarFooter, SidebarGroup, SidebarGroupAction, SidebarGroupContent, SidebarGroupLabel, SidebarHeader (+20 more)

### Community 4 - "Runtime Libraries & Radix Dependencies"
Cohesion: 0.06
Nodes (33): dependencies, cmdk@^1.0.0, embla-carousel-react@^8.3.0, input-otp@^1.2.4, lucide-react@^0.462.0, @radix-ui/react-aspect-ratio@^1.1.0, @radix-ui/react-radio-group@^1.2.0, @radix-ui/react-scroll-area@^1.1.0 (+25 more)

### Community 5 - "Toast Hook & Reducer Logic"
Cohesion: 0.11
Nodes (27): Toast, ToastAction, ToastActionElement, ToastClose, ToastDescription, ToastProps, ToastTitle, toastVariants (+19 more)

### Community 6 - "App Shell & Page Composition"
Cohesion: 0.10
Nodes (13): App(), queryClient, Footer(), initialState, ThemeProvider(), ThemeProviderContext, ThemeProviderProps, ThemeProviderState (+5 more)

### Community 7 - "Package Manifest & UI Dependencies"
Cohesion: 0.08
Nodes (24): @hookform/resolvers@^3.9.0, @radix-ui/react-alert-dialog@^1.1.1, @radix-ui/react-avatar@^1.1.0, @radix-ui/react-context-menu@^2.2.1, @radix-ui/react-menubar@^1.1.1, @radix-ui/react-progress@^1.1.0, @radix-ui/react-slider@^1.2.0, @radix-ui/react-toggle@^1.1.0 (+16 more)

### Community 8 - "Dialog, Calendar & Pagination UI"
Cohesion: 0.11
Nodes (20): AlertDialogAction, AlertDialogCancel, AlertDialogContent, AlertDialogDescription, AlertDialogFooter(), AlertDialogHeader(), AlertDialogOverlay, AlertDialogTitle (+12 more)

### Community 9 - "e-POD Value Proposition Pitch"
Cohesion: 0.13
Nodes (22): Gallery Team Discussion Photo (e-POD exhibition booth), Advanced Tech (Pillar), Automatic Control (Feature), Car-Level Comfort (Pillar), Comprehensiveness (Feature List Section), Detachable Bikes (Feature), Durability (Feature), E-POD Tagline: The Future of Urban Mobility (+14 more)

### Community 10 - "Gallery Page & Image Asset Registry"
Cohesion: 0.11
Nodes (5): Badge(), BadgeProps, badgeVariants, GalleryImage, GalleryPage()

### Community 11 - "App TypeScript Configuration"
Cohesion: 0.10
Nodes (20): compilerOptions, allowImportingTsExtensions, baseUrl, isolatedModules, jsx, lib, module, moduleDetection (+12 more)

### Community 12 - "Tech Background Image Assets"
Cohesion: 0.15
Nodes (18): Circuit Board Background (macro photograph), White Barcode / Asset-Label Sticker, Copper Traces and Solder Mask, Dark Teal / Cyan Color Grading, Metal Edge Connectors (USB / HDMI / Port Housings), Printable Circuit Board (PCB), QFP Microcontroller / IC Package, Shallow Depth of Field (bokeh foreground/background blur) (+10 more)

### Community 13 - "Navbar, Buttons & Contact Form"
Cohesion: 0.19
Nodes (9): Navbar(), NavbarProps, Button, Input, Textarea, TextareaProps, ContactUsPage(), HomePage() (+1 more)

### Community 14 - "Architecture & Repo Conventions"
Cohesion: 0.12
Nodes (13): Two-Location Asset Strategy, e-POD Urban Commuter Vehicle, Dual Font Loading (Orbitron + Inter), Jedlik Motors, @/ Path Alias to src/, shadcn/ui Component Convention, index.html SPA Document Shell, Favicon & PWA Icons (+5 more)

### Community 15 - "EV Summit Speakers & Partners"
Cohesion: 0.16
Nodes (18): Ashok Leyland - SR. Vice President, Aventose Energy, Mr. Babu Ramachandran - Co-founder & COO, Soorya EV, CAAR - Knowledge Partner, Cosmo - Leak Protection Partner, Emote Electric Pvt Ltd - CEO, EV Panel Discussion Seating Five Industry Leaders, EV Update Tamil Nadu Summit 2026 (+10 more)

### Community 16 - "shadcn Components Configuration"
Cohesion: 0.12
Nodes (16): aliases, components, hooks, lib, ui, utils, rsc, $schema (+8 more)

### Community 17 - "Radix Form & Label Components"
Cohesion: 0.18
Nodes (14): @radix-ui/react-label@^2.1.0, @radix-ui/react-label, FormControl, FormDescription, FormFieldContext, FormFieldContextValue, FormItem, FormItemContext (+6 more)

### Community 18 - "Command Palette Components"
Cohesion: 0.15
Nodes (15): Command, CommandDialog(), CommandDialogProps, CommandEmpty, CommandGroup, CommandInput, CommandItem, CommandList (+7 more)

### Community 19 - "Node TypeScript Configuration"
Cohesion: 0.12
Nodes (15): compilerOptions, allowImportingTsExtensions, isolatedModules, lib, module, moduleDetection, moduleResolution, noEmit (+7 more)

### Community 20 - "Carousel UI Component"
Cohesion: 0.17
Nodes (13): Carousel, CarouselApi, CarouselContent, CarouselContext, CarouselContextProps, CarouselItem, CarouselNext, CarouselOptions (+5 more)

### Community 21 - "Alert UI Component"
Cohesion: 0.20
Nodes (11): class-variance-authority@^0.7.1, class-variance-authority, Alert, AlertDescription, AlertTitle, alertVariants, ToggleGroup, ToggleGroupContext (+3 more)

### Community 22 - "e-POD Booth Presentation Photo"
Cohesion: 0.18
Nodes (14): Neighbouring Booth Sign - ACME India Medical Drones, Glossy Black Display Counter, Booth Number A188, Delegate Badge - Vivek Todar, Government Incubator, e-POD Fully Enclosed Two-Wheeler, e-POD Hero Image on Laptop Screen, Exhibition Hall Venue (Trade Show Floor), Global Startup Summit 2026 Banner (Startup India) (+6 more)

### Community 23 - "Supabase Client & Generated Types"
Cohesion: 0.17
Nodes (11): supabase, CompositeTypes, Constants, Database, DatabaseWithoutInternals, DefaultSchema, Enums, Json (+3 more)

### Community 24 - "e-POD Prototype Photo Collage"
Cohesion: 0.20
Nodes (12): Alloy Wheels with Machined Five-Spoke Rims, Clear Polycarbonate Canopy / Windscreen, Electric Hub Motor Drive Unit, Jedlik e-POD Prototype Vehicle, Exposed Rear Suspension Links and Hub Drive Unit, Outdoor Prototype Test / Photo Shoot Setting, Prototype Build Stage (Unfinished Bodywork), Red Rear Light Bar (+4 more)

### Community 25 - "e-POD Exhibition Display"
Cohesion: 0.29
Nodes (12): e-POD Exhibition Display at Global Startup Summit 2025, Advanced Tech (V2X Communication, Self-Balancing), Blue Exhibition Display Wall with Monitors, Car-Level Comfort (AC, Push-Button Seats, No Helmet), Comprehensive Safety Features (Airbag, AI-seat, seatbelt, Traction, UV, Anti-lock, etc.), e-POD Vehicle Prototype (Exposed-Frame Configuration), Exhibition Booth Setup (Tables, Chairs, Lighting Fixtures), IIT Madras Global Startup Summit 2025 Booth Branding (+4 more)

### Community 26 - "Unpainted e-POD Prototype Side View"
Cohesion: 0.36
Nodes (11): Angular Tron Design Language in Vehicle Form, Coil-Over Shock Absorber, Rear Disc Brake and Hub Drivetrain Unit, Single-Seat Driver Cabin and Steering Column, e-POD Urban Commuter Vehicle Prototype, Faceted Angular Body Shell, Front Multi-Spoke Alloy-Style Wheel, e-POD Side View Gallery Photograph (+3 more)

### Community 27 - "Chassis Prototype at AMS Incubator"
Cohesion: 0.32
Nodes (11): Alloy Wheel with Road Tyre, AMS Incubator, Battery Pack and Wiring Harness, e-POD Rolling Chassis Prototype, Traction Motor and Rear Axle Drive Unit, Centre for Entrepreneurship Development, Gallery Photo: Jedlik Motors Team with Chassis Prototype, M Kumar Jubilee Building, Chennai (+3 more)

### Community 28 - "Workshop Bench-Test Rig"
Cohesion: 0.24
Nodes (11): Corrugated Metal Sheet Workshop Shed, Driving Seat with Purple Cushion Cover, EV Prototype Tube-Frame Chassis (Yellow), Iterative EV Prototyping Workflow (Build, Test, Debug in a Small Shed), Kanban Board of Colour-Coded Sticky Notes, Electric Motor, Controller and Exposed Wiring, Portable Air Cooler / Evaporative Cooling Unit, Prototype Build Team (Three Members in Workshop) (+3 more)

### Community 29 - "Root TypeScript Configuration"
Cohesion: 0.17
Nodes (11): compilerOptions, allowJs, baseUrl, noImplicitAny, noUnusedLocals, noUnusedParameters, paths, skipLibCheck (+3 more)

### Community 30 - "Repo Workflow & Tooling Constraints"
Cohesion: 0.20
Nodes (8): Lovable Two-Way Sync, GitHub Codespaces Workflow, Custom Domain Connection, Local Clone & Dev Workflow, GitHub Web Editor Workflow, Lovable Auto-Commit of Edits, Lovable Share-to-Publish Deployment, Lovable Project Workspace

### Community 31 - "Booth Counter Product Presentation"
Cohesion: 0.36
Nodes (11): Jedlik Motors Exhibition Booth Photo (e-POD), ACME India Medical Drones (Booth A187), Jedlik Team Member at Booth Counter, Exhibition Booth Numbering Scheme (A187-A189), Exhibition Hall Overhead HVAC Ducting, Modular Exhibition Partition Walls, Global Startup Summit 2025 (Disrupt to Rise), Jedlik e-POD Promotional Screen on Laptop Kiosk (+3 more)

### Community 32 - "Two Delegates at Summit Booth"
Cohesion: 0.35
Nodes (10): ACME India Medical Drones Booth (stall A187), AI India Media / Life Saving Innovation Signage, Telemetry Dashboard Software on Exhibit Laptop, Exhibition Hall Venue (Carpeted Hall, Ducted AC Units, Stall Numbers), Gallery Event Duo Photo, Global Startup Summit (exhibition booth signage, stall A188), Momcard Booth (MOM Co-owned Movement / climate-tech startup), Roll-up Startup Banner (Pvt Ltd, Drone Services) (+2 more)

### Community 33 - "Chart UI Components"
Cohesion: 0.27
Nodes (10): ChartConfig, ChartContainer, ChartContext, ChartContextProps, ChartLegendContent, ChartStyle(), ChartTooltipContent, getPayloadConfigFromPayload() (+2 more)

### Community 34 - "e-POD Booth Display Unit"
Cohesion: 0.27
Nodes (9): ACME India Medical Drones (Neighbouring Stall), Momcard Climate Fintech IFC Exhibit Banner, Company Representative Posing Beside Vehicle, e-POD Specifications Poster (EPOD, 0.45s, 30+km range, 3hrs charging), e-POD Vehicle Display Unit, Jedlik Motors Exhibition Booth Display, Global Startup Summit 2025 (IIT Madras), Jedlik Motors Brand Presence (+1 more)

### Community 35 - "Chassis Under Construction"
Cohesion: 0.38
Nodes (9): Gallery Image: Vehicle Chassis Under Construction, Battery Enclosure Bay Under Frame Floor, e-POD Prototype Chassis Build Stage, Front Wheel Hub with Disc Brake Caliper, Low-Voltage Wiring Harness Routing, Protective Bubble-Wrap Covering of Installed Components, Rear-Mounted Electric Drive Motor and Controller, Steering Wheel with Digital Instrument Cluster (+1 more)

### Community 36 - "Card UI Component"
Cohesion: 0.38
Nodes (7): Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle, FeaturesPage()

### Community 37 - "Sheet UI Component"
Cohesion: 0.24
Nodes (9): SheetContent, SheetContentProps, SheetDescription, SheetFooter(), SheetHeader(), SheetOverlay, SheetTitle, sheetVariants (+1 more)

### Community 38 - "Jedlik Logo Typography System"
Cohesion: 0.39
Nodes (8): Chevron-Style "K" Glyph, Angular Geometric Display Typeface, Jedlik Logo (transparent PNG), "Jedlik" Wordmark, "Redefine the class." Tagline, Rounded-Outline Badge Frame, Squarish Techno Tagline Typeface, White-on-Transparent Colorway (dark-background variant)

### Community 39 - "FounderVox Press Composite"
Cohesion: 0.42
Nodes (8): Founder Portrait (smiling man in black suit), FounderVox Article Header Graphic (Jedlik promo composite), Jedlik Brand Logo, Jedlik Concept Vehicle (white futuristic urban EV), Tagline: Redefine the class., Concept Vehicle Front View Rendering, Concept Vehicle Side Three-Quarter View Rendering, Concept Vehicle Top View Rendering

### Community 40 - "e-POD Urban Deployment Use Cases"
Cohesion: 0.44
Nodes (9): LinkedIn Comment Thread Screenshot (linkedin-10.png), Delivery Professionals Use Case, e-POD Urban Commuter Vehicle Concept, Comment by lasya123_4: "Much needed... Gr8 news", Micro Ambulance Use Case, Comment by nikhilgangamkote: "Amazing for police patrol, delivery profession people & micro ambulance !!!" (3w, 5 likes), Police Patrol Deployment Use Case, Comment by r_ii_s_h_a_d: "Nice concept" (+1 more)

### Community 41 - "LinkedIn Endorsement Thread"
Cohesion: 0.33
Nodes (6): Dnyanesh Ramesh Rahane (LinkedIn commenter, '3rd+' connection, Seasoned Leader heading design and development at Powertrain), Jedlik Motors, LinkedIn Comment Thread on Jedlik Motors e-POD Post (Validation Screenshot), Social proof / market validation of the e-POD concept via LinkedIn endorsements, Nitin Shrivastava (LinkedIn commenter, '2nd' degree connection, guiding force / veteran scaling advisor), Shashidar Rao K P (LinkedIn commenter, '2nd' connection, Business Owner at DroneMaker India)

### Community 42 - "Inbound Enquiry Email"
Cohesion: 0.42
Nodes (8): Coimbatore (Launch City), Email Screenshot: Reader Enquiry About e-POD Product Launch (mail-10), Entrackr (Mentorship/Startup Discovery Platform), Gmail Dark-Theme Message View UI, Recipient Address info@jedlik.in (Jedlik Motors Contact Inbox), e-POD Product Launch on 9th October, Sagar (Sender / Account Owner), TLS Transport Security Indicator

### Community 43 - "Mentors Page & Vehicle Reveal"
Cohesion: 0.22
Nodes (5): lucide-react, ExperienceEntry, Mentor, mentors, MentorsPage()

### Community 44 - "e-POD Nighttime Full View"
Cohesion: 0.39
Nodes (8): Alloy Wheels, Angular Faceted Bodywork, e-POD Full-View Photograph, e-POD Prototype Vehicle, Exposed Rear Suspension with Coil Spring and Shock Absorber, Nighttime Cobblestone Street Test Setting, Rear Red Light Bar, Transparent Canopy / Windscreen

### Community 45 - "Trade Show Booth Crowd"
Cohesion: 0.39
Nodes (9): Gallery Event Booth Crowd (photo), Crowd of trade-show attendees and visitors, Expo aisle booth marker A166, Jedlik E-POD brand banner with tagline 'The Future of Urban Mobility', e-POD vehicle on display at booth, Jedlik Motors exhibition booth (E-POD banner), Neighbor booth: Acme India Medical Drones, Booth staff engagement / reception desk (+1 more)

### Community 46 - "Validation Collage Page"
Cohesion: 0.28
Nodes (5): DialogTitle, CollageTile(), ValidationPage(), ValidationTile, validationTiles

### Community 47 - "Exhibition Hall Showcase"
Cohesion: 0.32
Nodes (8): Event Lanyard and QR-Code ID Badge, Exhibition Hall Venue, Exhibitor Booth with Display Screens, Industry Exhibition / Showcase Event, Mano (photographed subject), Roll-Up Banners and Partition Walls, Thumbs-Up Pose, Trade Show Team Portrait (Mano)

### Community 48 - "Enclosed EV Endorsement Post"
Cohesion: 0.46
Nodes (7): LinkedIn Post: Fully Enclosed Electric Two-Wheeler Endorsement, Arpit Soni, City Commuting, e-POD Fully Enclosed Electric Two-Wheeler, Techcirclehub (Tech News Media Website), Third-Party Endorsement of the Vehicle Concept, Urban Mobility

### Community 49 - "Purchase Intent Comment"
Cohesion: 0.32
Nodes (7): Commenter @ceaser3571, LinkedIn Comment: "I would really like to buy", Engagement Metrics: 1 Like, 1 Reply, Jedlik Motors (Brand), Jedlik Motors Brand Reply Thread, LinkedIn Post Comment Section (Dark UI), Purchase Intent Signal

### Community 50 - "e-POD MVP & Feature Priorities"
Cohesion: 0.36
Nodes (8): Roof Level of Protection in an Accident, Air Conditioning Not a Major Concern, Krishna K. (LinkedIn commenter, 3rd+, Agile/Sr Technical Program Manager, Ex HCL, Ex Optum), LinkedIn Post: Congratulations on reaching MVP for the e-POD vehicle, MVP Readiness of the Vehicle, Path from MVP to Production Line and Market, Goal: Seeing the Vehicle on the ROAD, Roof as Protection from Heat, Sun and Dust

### Community 51 - "Innovation & Compromise Post"
Cohesion: 0.43
Nodes (6): e-POD, Transforming Enterprise Tech Investments into Measurable Business Outcomes, Gopan Gopinath, LinkedIn Post Screenshot: Gopan Gopinath on e-POD, Road from Prototype to Production, Urban Mobility Tradeoff: Two-Wheeler Agility vs Four-Wheeler Protection

### Community 52 - "Media Coverage Page"
Cohesion: 0.25
Nodes (3): MediaCoveragePage(), MediaItem, mediaItems

### Community 53 - "Chassis Workshop Build Stage"
Cohesion: 0.46
Nodes (8): AI-Generated Content Watermark, Multi-Spoke Alloy Wheel Rim, Corrugated Metal Workshop Shed, Gallery Photo: Chassis Workshop, Unfinished Prototype Build Stage, Road-Width Tire / Road Wheel, Steering Wheel Assembly on Chassis, Tubular Space-Frame Chassis

### Community 54 - "Jedlik Team Exhibition Booth"
Cohesion: 0.46
Nodes (8): Adjacent Startup Exhibitor Booths (ACME India Medical Drones), e-POD Vehicle Display Unit, Global Startup Summit 2025, Jedlik Motors Exhibition Booth, Jedlik Motors Team Booth Photo, STARTUPS Zone Signage, Jedlik Team Members at Booth, Tented Exhibition Hall Structure

### Community 55 - "Tron Hero Banner Scene"
Cohesion: 0.36
Nodes (7): Tron Hero Background Image, Red Cable-Stayed Bridge Backdrop, Light-Cycle Cable Suspension, Night City Skyline Backdrop, e-POD Vehicle Render (Hero), Hero Section Banner Asset, Glowing Red Light Trails

### Community 56 - "Drawer UI Component"
Cohesion: 0.29
Nodes (6): DrawerContent, DrawerDescription, DrawerFooter(), DrawerHeader(), DrawerOverlay, DrawerTitle

### Community 57 - "Navigation Menu UI Component"
Cohesion: 0.32
Nodes (7): NavigationMenu, NavigationMenuContent, NavigationMenuIndicator, NavigationMenuList, NavigationMenuTrigger, navigationMenuTriggerStyle, NavigationMenuViewport

### Community 58 - "Select UI Component"
Cohesion: 0.32
Nodes (7): SelectContent, SelectItem, SelectLabel, SelectScrollDownButton, SelectScrollUpButton, SelectSeparator, SelectTrigger

### Community 59 - "Supabase Contact Form Backend"
Cohesion: 0.29
Nodes (4): contact_messages Table, Resend Email Provider, send-contact-email Edge Function, Supabase Contact Form Flow

### Community 60 - "Toast Provider & Theme Hooks"
Cohesion: 0.29
Nodes (6): next-themes@^0.3.0, sonner@^1.5.0, next-themes, sonner, Toaster(), ToasterProps

### Community 61 - "EFU Prototype Vehicle Features"
Cohesion: 0.43
Nodes (6): Black Alloy Wheels with Disc Brakes, EFU Article - Prototype Vehicle Photograph, Exposed Rear Suspension and Axle, Faceted Composite Shell Body, Red Rear Light Bar, Transparent Canopy Cockpit

### Community 62 - "Entrackr Press Hero Image"
Cohesion: 0.38
Nodes (6): Jedlik e-POD Urban Commuter Vehicle, Jedlik Motors Founder Portrait, Jedlik Motors Brand, Jedlik Motors Press Article Hero Image, "Redefine the class." Brand Tagline, Three-View Vehicle Render Set (front, 3/4 side, top)

### Community 63 - "Nasreen Team Portrait"
Cohesion: 0.48
Nodes (7): Out-of-Focus Blue Vehicle in Background, Badge Name Text "Nasreen Bas..." (partially cropped), Employee ID Badge with Photo and Name, Jedlik Lanyard and Badge Branding, Outdoor Setting with Large Tree Trunk, Teal Floral Embroidered Outfit, Nasreen - Jedlik Team Member Portrait

### Community 64 - "Prathiba Event Portrait"
Cohesion: 0.33
Nodes (6): BELIEVE Branded Lanyard Strap, Black Ribbed Knit Top, Conference/Event ID Badge, Prathiba (team member, subject of the portrait), RAJALAKSHMI Event Lanyard, Prathiba Team Portrait (public/Prathiba.jpg)

### Community 65 - "Pre-Booking Video Thumbnail"
Cohesion: 0.43
Nodes (7): Pre-Booking Video Thumbnail (public/pre-booking-video-thumb.jpg), Coming Soon to Your Streets, e-POD Urban Commuter Vehicle 3D Render, Jedlik Logo with 'Redefine the class.' Tagline, Letterboxed 16:9 Video Banner Layout, PRE-MVP Testing Message, Tron-Style Neon City Backdrop

### Community 66 - "Raguram Professional Portrait"
Cohesion: 0.43
Nodes (7): Formal Business Attire (Dark Suit and Shirt), Indoor Plants and Slatted Window Blinds, Office / Indoor Seating Setting, Raguram Professional Portrait, Raguram (Team Member / Subject of Portrait), Team Member Profile Photo Asset, Runtime-Referenced Team Photo on Website

### Community 67 - "Market Expansion Endorsement"
Cohesion: 0.48
Nodes (6): LinkedIn Comment Screenshot (Validation Post 14), Long-Standing Expectation for an EV Product Like This, Market Expansion Opportunity if the Product Works Well, @ramcotex (LinkedIn Commenter), LinkedIn Comment by @ramcotex Praising the Team's Work, Target Metro Markets: Bangalore, Mumbai, Delhi, Chennai

### Community 68 - "Collaboration Enquiry Email"
Cohesion: 0.52
Nodes (6): Autonomous Two-Wheeler (e-POD), Prospective Collaboration / Enquiry Lead, Contact Channel Validation (lead capture), Inbound Email Screenshot (mail-9.png), info@jedlik.in (Contact Address), Jedlik Motors

### Community 69 - "Co-Founder 1 Headshot"
Cohesion: 0.38
Nodes (7): Bright Blurred Office Backdrop with Bookshelf, Co-founder 1 Headshot Portrait, Formal Business Attire (Navy Suit, White Shirt, Striped Tie), Male Subject, Neutral Confident Expression, Professional Headshot Convention, Team Profile Photo Role

### Community 70 - "e-POD Outdoor Night Photo"
Cohesion: 0.43
Nodes (6): e-POD Outdoor Vehicle Photo, e-POD Prototype Vehicle, Exposed Wheel Motor Hub Assembly, Faceted Angular Bodywork, Glazed Cabin Canopy, Outdoor Cobblestone Street Setting

### Community 71 - "e-POD Prototype Gallery Photo"
Cohesion: 0.62
Nodes (7): Alloy Wheel with Low-profile Tyre, Boxy Faceted Body Shell, e-POD Prototype Vehicle, Extended Front Hood Fairing, e-POD Prototype Gallery Photograph, Outdoor Paved Setting with Foliage, Transparent Acrylic Windscreen

### Community 72 - "TN Summit Document Review"
Cohesion: 0.52
Nodes (7): Media coverage photo: EV, Electric Mobility & Tamil Nadu, Business representative in navy blazer holding papers and keys, LinkedIn post 'EV, Electric Mobility & Tamil Nadu' by varun-rk, Jedlik Motors media coverage gallery page, Official summit document / letter under review, Senior official in navy suit pointing at the document, TN Summit (Tamil Nadu government summit / Global Investors Meet branding)

### Community 73 - "npm Scripts & Tasks"
Cohesion: 0.33
Nodes (6): scripts, build, build:dev, dev, lint, preview

### Community 74 - "Jedlik Browser Favicon 32px"
Cohesion: 0.40
Nodes (6): Near-Black Square Background, Rounded Rectangle Brand Badge Frame, Jedlik Browser Favicon (32x32), Jedlik Wordmark, Small Tagline Line Beneath Badge, "Redefine the class." Slogan

### Community 75 - "Nishanth Team Portrait"
Cohesion: 0.40
Nodes (5): NEW YORK Hoodie Branding (garment text on chest), Nishanth Portrait Photo (headshot asset), Nishanth (team member portrait subject), Double Thumbs-Up Gesture, Underground Transit Station Setting (blurred purple-lit platform corridor)

### Community 76 - "Placeholder SVG Graphic"
Cohesion: 0.60
Nodes (6): Placeholder SVG (1200x1200 neutral image placeholder), Crossed Diagonal Crosshair Lines, Fade-to-Transparent Gradient Stroke Defs (linearGradient a/b/c/d), Neutral Light Gray Canvas (#EAEAEA, rounded 3px), Picture/Photo Icon Glyph (clipped, even-odd fill #666), Concentric Circle Badge (137px halo + 114px white disc)

### Community 77 - "LinkedIn Comment Thread"
Cohesion: 0.40
Nodes (6): gautham.a.e (LinkedIn commenter), gautham.a.e comment: "amazing,", LinkedIn Post Comment Screenshot (linkedin-12.png), poomariesakki (LinkedIn commenter), poomariesakki comment: two heart emojis, Rainbow ring profile highlight on gautham.a.e avatar

### Community 78 - "Europe & Cold-Winter Targeting"
Cohesion: 0.40
Nodes (5): Bridge Green Upcycle, Cold winter countries as a target market for the product, Europe as a target market for the product, LinkedIn post screenshot by R Ravindran (VP Head of Technology @ Bridge Green Upcycle), R Ravindran (VP Head of Technology @ Bridge Green Upcycle)

### Community 79 - "Upcoming Generation Endorsement"
Cohesion: 0.40
Nodes (5): Jedlik Motors, LinkedIn Comment by Veer Pratham Saxena, LinkedIn Post Screenshot (Validation Evidence), Pasal Wealth, Veer Pratham Saxena

### Community 80 - "Founder Headshot Portrait"
Cohesion: 0.40
Nodes (5): Vertical-Slat Glazed Window Backdrop, Beige Leather Armchair Seating, Founder Headshot Photograph (src/assets/founder.jpg), Portrait Subject in Dark Blazer and Dark Shirt, Indoor Tropical Foliage (Cordyline / Dieffenbachia)

### Community 81 - "Matrix Digital Rain Background"
Cohesion: 0.47
Nodes (5): Cascading Code Glyph Columns, Matrix Digital Rain Background Image, Green-on-Black Phosphor Palette, Selective Focus Gradient (Blurred Left, Sharp Right), Wide Landscape JPEG Background Format

### Community 82 - "EV Update Media Coverage"
Cohesion: 0.47
Nodes (4): EV Update Media Logo (image asset), EV Update Media E-Magazine Feature on Jedlik Motors, EV Update Media, www.evupdatemedia.com

### Community 83 - "Tailwind CSS Configuration"
Cohesion: 0.40
Nodes (4): tailwindcss-animate@^1.0.7, tailwindcss@^3.4.11, tailwindcss, tailwindcss-animate

### Community 84 - "Android Chrome 192px Icon"
Cohesion: 0.50
Nodes (4): Jedlik Android Chrome 192x192 PWA Icon, Jedlik Wordmark in Rounded Rectangle Frame, PWA / Chrome Home-Screen Install Asset, "Redefine the class." Brand Tagline

### Community 85 - "Android Chrome 512px Icon"
Cohesion: 0.60
Nodes (5): Android Chrome Browser Icon Asset, Jedlik Wordmark Logo, Monochrome White-on-Black Logo Variant for Small-Size App Icons, "Redefine the class." Brand Tagline, Rounded-Rectangle Keyline Device Around Wordmark

### Community 86 - "Apple Touch Icon"
Cohesion: 0.60
Nodes (4): Apple Touch Icon (180x180 PNG Brand Tile), iOS Home Screen / Apple Touch Branding Asset, Jedlik Wordmark (rounded-rectangle logotype), 'Redefine the class.' Tagline

### Community 87 - "Jedlik Favicon 16px"
Cohesion: 0.60
Nodes (4): Near-black #111111 background canvas, Jedlik Favicon 16x16 Icon, Jedlik Wordmark Badge (rounded rectangle outline), "Redefine the class." tagline line

### Community 88 - "Global Startup Summit Badge"
Cohesion: 0.60
Nodes (3): Global Startup Summit 2025, Global Startup Summit 2025 Event Badge (image), SLIM FIT (summit organizer / brand)

### Community 89 - "Startuppedia Press Feature"
Cohesion: 0.70
Nodes (4): e-POD Prototype Under Construction on Roadside, Founder Portrait (Startuppedia Article Hero), Split-Screen Startup Feature Header Layout, Startuppedia Logo Badge

### Community 90 - "Shankar Circular Avatar Portrait"
Cohesion: 0.40
Nodes (5): Shallow-Depth-Of-Field Office Backdrop, Business Formal Attire in Corporate Portrait, Circular Avatar Image Mask, Dark Neutral Square Backing Around Circular Crop, Professional Executive Headshot Portrait

### Community 91 - "Battery-as-a-Service Discussion"
Cohesion: 0.50
Nodes (5): Battery as a Service, Daily commuter (target buyer), On-road cost, Battery bundled into sticker price, tatvacrm (LinkedIn commenter)

### Community 92 - "Endorsement of Solving in India"
Cohesion: 0.50
Nodes (5): Comment Action Bar (Like, Dislike, Reply), Attempting to Solve the Problem in India, LinkedIn Comment: Endorsement of an Effort to Solve the Problem in India, LinkedIn Post Thread Receiving the Comment, Yogesh Borhade (@yogeshborhade2760)

### Community 93 - "Be10x Positive Comment"
Cohesion: 0.50
Nodes (4): Be10x, LinkedIn Comment Screenshot (Paras L., 2w), Paras L. (LinkedIn user, 3rd+), LinkedIn Comment: "thats great!!"

### Community 95 - "Skyful Brand Logo"
Cohesion: 0.90
Nodes (5): Deep Purple and Gold Brand Palette, Tagline: Where wonderful opportunities await your brand, Stylized Gold S Monogram, Skyful Brand Logo, SKYFUL Wordmark

### Community 96 - "Startup News Tamil Logo"
Cohesion: 0.60
Nodes (5): India's First Live Startup News, On-Air & On-Road, On-Air Play Badge, Rocket Icon (Launch Metaphor), Startup News Tamil Logo, Three-Line Wordmark (STARTUP / NEWS / TAMIL)

### Community 98 - "Akash Outdoor Portrait"
Cohesion: 0.67
Nodes (3): Outdoor Greenery Background (trees, white building, lawn), Akash Portrait Photograph (headshot, outdoor), Akash (portrait subject / team member headshot)

### Community 99 - "Mohan Outdoor Portrait"
Cohesion: 0.83
Nodes (3): Mohan, Outdoor Roadside Setting with Bokeh Background, Portrait Photograph of Mohan (public/Mohan-v2.jpg)

### Community 100 - "Srikanthan Corporate Portrait"
Cohesion: 0.67
Nodes (3): Four-Point Star Watermark in Lower-Right Corner, Srikanthan Sridharan Portrait (public/Srikanthan.jpg), Srikanthan Sridharan (person depicted)

### Community 101 - "Swathi Mentor Portrait"
Cohesion: 0.83
Nodes (4): Swathi.jpg — mentor portrait photograph asset, Mechanical Mentor profile (Jedlik Motors mentors roster), Professional headshot portrait convention (plain light backdrop, centered head-and-shoulders framing, neutral smile), Swathi Thombarappu

### Community 102 - "GSAS Congratulatory Post"
Cohesion: 0.83
Nodes (3): GSAS Micro Systems Private Limited, LinkedIn Post: Congratulations and good luck, Ravi Chandra Indurti (Associate Director - Sales, GSAS Micro Systems)

### Community 103 - "Vishnu Team Portrait"
Cohesion: 0.50
Nodes (4): Vishnu Team Portrait Photo (public/Vishnu.jpg), Outdoor evening street setting with parked motorcycles and trees, Formal half-body portrait composition in dark navy blazer and white shirt, Vishnu - R&D Operations team member (person depicted)

### Community 104 - "Co-Founder 2 Headshot"
Cohesion: 0.83
Nodes (3): Co-Founder 2 Headshot Portrait (JPEG image asset), Founder Headshot Portrait Asset, Plain White Background Cutout

### Community 105 - "Free Trial QR Code"
Cohesion: 0.67
Nodes (4): Free Trial Registration Form (FreeTrialregistration), Free Trial QR Code Image, QR Code Finder Patterns (Position Detection Marks), Zoho Forms FreeTrialregistration Permalink

### Community 108 - "Harini Team Portrait"
Cohesion: 1.00
Nodes (3): Frosted Glass Partition With Polka-Dot Decals (Portrait Backdrop), Formal Corporate Headshot Style (Dark Blazer, Neutral Smile, Frontal Framing), Harini Team Portrait Photograph

### Community 109 - "Muthuram Studio Portrait"
Cohesion: 1.00
Nodes (3): Muthuram.jpg Portrait Photograph, Professional Headshot Portrait Convention, Team Member Profile Photo Asset

## Ambiguous Edges - Review These
- `Jedlik Lanyard and Badge Branding` → `Out-of-Focus Blue Vehicle in Background`  [AMBIGUOUS]
  public/Nasreen.jpg · relation: conceptually_related_to
- `RAJALAKSHMI Event Lanyard` → `Conference/Event ID Badge`  [AMBIGUOUS]
  public/Prathiba.jpg · relation: references
- `Srikanthan Sridharan Portrait (public/Srikanthan.jpg)` → `Four-Point Star Watermark in Lower-Right Corner`  [AMBIGUOUS]
  public/Srikanthan.jpg · relation: conceptually_related_to
- `Small Tagline Line Beneath Badge` → `"Redefine the class." Slogan`  [AMBIGUOUS]
  public/favicon-32x32.png · relation: conceptually_related_to
- `LinkedIn Comment: Endorsement of an Effort to Solve the Problem in India` → `LinkedIn Post Thread Receiving the Comment`  [AMBIGUOUS]
  public/validation/linkedin-16.png · relation: references
- `Recipient Address info@jedlik.in (Jedlik Motors Contact Inbox)` → `TLS Transport Security Indicator`  [AMBIGUOUS]
  public/validation/mail-10.png · relation: conceptually_related_to
- `Exposed Rear Suspension Links and Hub Drive Unit` → `Electric Hub Motor Drive Unit`  [AMBIGUOUS]
  src/assets/epod-vehicle.jpg · relation: references
- `Unfinished Prototype Build Stage` → `AI-Generated Content Watermark`  [AMBIGUOUS]
  src/assets/gallery-chassis-workshop.jpg · relation: conceptually_related_to
- `Mr. Raguram SK - Founder, Jedlik Motors` → `Seated Panelist Speaking into Handheld Microphone`  [AMBIGUOUS]
  src/assets/gallery-ev-summit-panel.jpg · relation: semantically_similar_to
- `ACME India Medical Drones Booth (stall A187)` → `Displayed Autonomous Rover / Drone Vehicle with Wheeled Chassis`  [AMBIGUOUS]
  src/assets/gallery-event-duo.jpg · relation: conceptually_related_to
- `Comprehensiveness (Feature List Section)` → `Automatic Control (Feature)`  [AMBIGUOUS]
  src/assets/gallery-team-discussion.jpg · relation: references
- `Comprehensiveness (Feature List Section)` → `Detachable Bikes (Feature)`  [AMBIGUOUS]
  src/assets/gallery-team-discussion.jpg · relation: references
- `Comprehensiveness (Feature List Section)` → `Durability (Feature)`  [AMBIGUOUS]
  src/assets/gallery-team-discussion.jpg · relation: references
- `Comprehensiveness (Feature List Section)` → `Mobility Protection (Feature)`  [AMBIGUOUS]
  src/assets/gallery-team-discussion.jpg · relation: references
- `Comprehensiveness (Feature List Section)` → `VOX Communication (Feature)`  [AMBIGUOUS]
  src/assets/gallery-team-discussion.jpg · relation: references
- `Jedlik Team Representatives at Booth` → `Delegate Badge - Vivek Todar, Government Incubator`  [AMBIGUOUS]
  src/assets/gallery-team-photo.jpg · relation: conceptually_related_to
- `Global Startup Summit 2026 Banner (Startup India)` → `Delegate Badge - Vivek Todar, Government Incubator`  [AMBIGUOUS]
  src/assets/gallery-team-photo.jpg · relation: conceptually_related_to
- `Anna Incubator (AIC)` → `Amber-on-near-black brand scheme of the thumbnail`  [AMBIGUOUS]
  src/assets/media-anna-incubator.jpg · relation: rationale_for

## Knowledge Gaps
- **96 isolated node(s):** `Resend Email Provider`, `@/ Path Alias to src/`, `GitHub Web Editor Workflow`, `GitHub Codespaces Workflow`, `Lovable Share-to-Publish Deployment` (+91 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 286 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **24 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `cn()` connect `Navigation & Menu UI` to `Form & Input UI Components`, `Chart UI Components`, `Sidebar, Tooltip & Layout Primitives`, `Card UI Component`, `Sheet UI Component`, `Toast Hook & Reducer Logic`, `Dialog, Calendar & Pagination UI`, `Gallery Page & Image Asset Registry`, `Navbar, Buttons & Contact Form`, `Validation Collage Page`, `Radix Form & Label Components`, `Command Palette Components`, `Carousel UI Component`, `Alert UI Component`, `Drawer UI Component`, `Navigation Menu UI Component`, `Select UI Component`?**
  _High betweenness centrality (0.107) - this node is a cross-community bridge._
- **What connects `Resend Email Provider`, `@/ Path Alias to src/`, `GitHub Web Editor Workflow` to the rest of the system?**
  _96 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Navigation & Menu UI` be split into smaller, more focused modules?**
  _Cohesion score 0.07039187227866474 - nodes in this community are weakly interconnected._
- **Why does `react` connect `Form & Input UI Components` to `Navigation & Menu UI`, `Sidebar, Tooltip & Layout Primitives`, `Runtime Libraries & Radix Dependencies`, `Toast Hook & Reducer Logic`, `App Shell & Page Composition`, `Package Manifest & UI Dependencies`, `Dialog, Calendar & Pagination UI`, `Gallery Page & Image Asset Registry`, `Navbar, Buttons & Contact Form`, `Radix Form & Label Components`, `Command Palette Components`, `Carousel UI Component`, `Alert UI Component`, `Chart UI Components`, `Card UI Component`, `Sheet UI Component`, `Mentors Page & Vehicle Reveal`, `Validation Collage Page`, `Media Coverage Page`, `Drawer UI Component`, `Navigation Menu UI Component`, `Select UI Component`, `Unused react-router NotFound`?**
  _High betweenness centrality (0.088) - this node is a cross-community bridge._
- **Should `Form & Input UI Components` be split into smaller, more focused modules?**
  _Cohesion score 0.07112375533428165 - nodes in this community are weakly interconnected._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Jedlik Lanyard and Badge Branding` and `Out-of-Focus Blue Vehicle in Background`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `RAJALAKSHMI Event Lanyard` and `Conference/Event ID Badge`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._