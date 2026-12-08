# HydroWatch — Fire Hydrant & Water Source Mapping System

## Overview

HydroWatch is a GIS-based Fire Hydrant and Water Source Mapping System designed exclusively for Bureau of Fire Protection (BFP) personnel. The application provides an interactive digital map for locating, managing, inspecting, and monitoring fire hydrants and alternative water sources, including rivers, deep wells, reservoirs, and water tanks. It integrates GPS geotagging, water source status monitoring, distance estimation, road accessibility assessment, and Tesseract Optical Character Recognition (OCR) for hydrant identification verification. The system aims to improve emergency response efficiency, reduce the time spent locating suitable water sources, and support informed decision-making during firefighting operations.

## Goals

1. Provide a centralized digital database of registered fire hydrants and alternative water sources within the BFP's jurisdiction.
2. Enable authorized BFP personnel to identify nearby suitable water sources within five seconds under normal operating conditions.
3. Provide up-to-date information on water source conditions, water pressure, availability, and road accessibility.
4. Reduce manual hydrant identification and verification errors through Tesseract OCR technology.
5. Improve emergency preparedness through systematic inspections, maintenance monitoring, and reporting.
6. Ensure the security and confidentiality of operational information through role-based access control.

## Core User Flow

1. BFP personnel sign in using their authorized credentials.
2. The system authenticates the user and displays the dashboard based on their assigned role.
3. The user accesses the interactive GIS map.
4. The user searches or filters water sources by barangay, source type, operational status, or location.
5. The user selects a water source marker to view its detailed information.
6. During an emergency, the user activates Emergency Response Mode.
7. The user enters or pins the fire incident location on the map.
8. The system identifies nearby water sources based on distance, recorded operational status, water availability, and road accessibility.
9. The user reviews the suggested water sources and selects the most suitable option.
10. The system displays the estimated distance and available navigation route.
11. Authorized personnel conduct inspections, register new water sources, or update existing records.
12. The system records all modifications and inspection activities in the audit logs.

## Features

### Authentication and Personnel Management

- Secure login and logout.
- Administrator-created BFP personnel accounts.
- Role-based access control.
- System Administrator, Fire Marshal, Fire Safety Inspector, and Firefighter roles.
- Personnel profile management.
- Account activation and deactivation.
- Session management and password security.

### Dashboard

- Total registered fire hydrants.
- Total alternative water sources.
- Operational water sources.
- Low-pressure water sources.
- Damaged and under-repair water sources.
- Pending and overdue inspections.
- Water source distribution per barangay.
- Recent system activities.
- Interactive statistics and charts.

### Interactive GIS Mapping

- Interactive mapping using Leaflet.js and OpenStreetMap.
- GPS-based location detection.
- Manual map pin placement.
- Color-coded water source markers.
- Marker clustering.
- Barangay-based filtering.
- Water source type and status filtering.
- Location and address search.
- Water source information popups.
- Map legend and navigation controls.

### Water Source Management

- Register, view, update, and archive water source records.
- Support for multiple water source types:
  - Fire hydrants
  - Rivers
  - Deep wells
  - Reservoirs
  - Water tanks
  - Ponds
  - Other approved water sources
- Unique water source identification numbers.
- Barangay, address, and landmark information.
- Latitude and longitude coordinates.
- Water source photographs.
- Recorded water pressure, flow rate, and estimated capacity, where applicable.
- Inspection and maintenance history.
- Additional remarks and operational limitations.

### Water Source Status Monitoring

- **Operational:** Reported functional and available.
- **Low Pressure:** Available with limited water pressure.
- **Damaged:** Non-functional or unavailable.
- **Under Repair:** Currently undergoing maintenance.
- **Unverified:** Pending inspection or verification.
- Automatic identification of outdated inspection records.
- Status change history.
- Date and time of last verification.

### Emergency Response Mode

- Fire incident location pinning.
- GPS-based incident location selection.
- Nearest water source identification.
- Straight-line and estimated road distance calculations.
- Estimated travel routes and travel times.
- Water source suitability recommendations.
- Operational status and accessibility filtering.
- Alternative water source recommendations.
- Warnings for unavailable or outdated water source records.
- Navigation assistance for responding firefighters.

### Road Accessibility Management

- Fire truck accessibility classification.
- Estimated road width information.
- Road surface condition.
- Road obstruction information.
- Narrow road identification.
- Vehicle access limitations.
- Water source approach and access notes.
- Photographic documentation of access routes.
- Accessible, Limited Access, Inaccessible, and Unverified classifications.

### OCR-Based Fire Hydrant Verification

- Fire hydrant identification plate scanning.
- Camera capture and image uploading.
- Image preprocessing.
- Text recognition using Tesseract.js.
- Automatic extraction of visible hydrant identification numbers.
- Comparison against existing database records.
- Detection of potential duplicate records.
- OCR confidence score.
- Manual correction of recognized text.
- Verification photograph storage.
- Verification history.

OCR is used to assist with hydrant identification and record matching. Physical inspection and water pressure testing remain necessary to verify operational condition.

### Inspection and Maintenance Management

- Schedule water source inspections.
- Record inspection dates and assigned personnel.
- Document physical condition.
- Record water pressure and flow measurements where applicable.
- Upload inspection photographs.
- Record defects and maintenance requirements.
- Update water source operational status.
- Maintain inspection and maintenance histories.
- Generate overdue inspection notifications.
- Review and approve inspection records.

### Reports and Analytics

- Water source inventory reports.
- Barangay-based water source reports.
- Operational status reports.
- Damaged hydrant reports.
- Inspection and maintenance reports.
- Road accessibility reports.
- Geographic water source coverage analysis.
- Date-range filtering.
- PDF and Excel report exporting.
- Printable reports.

### Offline Accessibility

- Access previously downloaded water source records.
- Offline viewing of available cached map areas.
- Display last synchronized information.
- Save pending inspection updates locally.
- Synchronize pending records when internet connectivity is restored.
- Clearly identify outdated or unsynchronized information.

### Audit Logs and Security

- User activity monitoring.
- Login and logout history.
- Water source record modification history.
- Inspection activity history.
- OCR verification history.
- Unauthorized access prevention.
- Database backup and recovery.
- Secure storage of operational information.

## Scope

### In Scope

- Responsive web-based application.
- Progressive Web App (PWA) support.
- Desktop, tablet, and mobile browser compatibility.
- Exclusive access for authorized BFP personnel.
- Centralized water source database.
- Geographic Information System (GIS) integration.
- Interactive fire hydrant and water source mapping.
- GPS geotagging.
- Tesseract OCR integration.
- Water source status monitoring.
- Distance estimation and routing.
- Emergency Response Mode.
- Fire truck accessibility assessment.
- Inspection and maintenance management.
- Dashboard and statistical analysis.
- Report generation and exporting.
- Offline data accessibility and synchronization.
- Personnel management.
- Role-based permissions.
- Audit logging.
- Database architecture capable of supporting multiple BFP fire stations in the future.

### Out of Scope

- Public user registration and access.
- LGU personnel accounts.
- Barangay official accounts.
- Citizen-submitted fire reports.
- Public crowdsourced water source information.
- Automated fire detection systems.
- IoT-based real-time water pressure monitoring.
- Physical fire hydrant installation and repair.
- Automated fire truck dispatching.
- Real-time fire truck fleet tracking.
- Emergency hotline and call center management.
- Artificial intelligence-based fire spread prediction.
- Facial recognition and biometric authentication.
- Native Android and iOS applications.
- Automatic certification of hydrant functionality using OCR.
- Guaranteed emergency vehicle routing without physical road verification.

## Success Criteria

1. Authorized BFP personnel can successfully sign in and access features according to their assigned roles.
2. Unauthorized users cannot access restricted system information.
3. Authorized personnel can register, view, update, and archive water source records.
4. Every registered water source with valid coordinates is displayed on the interactive map.
5. Water source markers display the correct operational status and source type.
6. Users can search and filter water sources by barangay, type, and operational status.
7. Users can manually pin a fire incident location or use available GPS coordinates.
8. The system can identify nearby suitable water sources within five seconds under normal operating conditions using an agreed test dataset.
9. The system displays estimated distances and available routes to selected water sources.
10. Tesseract OCR can extract visible identification numbers from readable hydrant photographs.
11. Users can manually correct inaccurate OCR results and verify matching records.
12. Authorized personnel can conduct and record water source inspections.
13. The system maintains historical inspection, maintenance, and status change records.
14. Users can identify outdated inspection information and unverified water sources.
15. Users can view recorded road accessibility information before selecting a water source.
16. Authorized users can generate, print, and export reports in PDF and Excel formats.
17. Previously synchronized water source information remains accessible without an internet connection.
18. Pending offline inspection updates can synchronize when connectivity is restored without silently overwriting conflicting records.
19. All significant system activities and record modifications are recorded in audit logs.
20. The application functions properly across supported desktop, tablet, and mobile browsers.