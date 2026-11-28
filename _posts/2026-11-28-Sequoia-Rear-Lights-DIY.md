---
title: "2008 Sequoia Rear Light DIY: White Auxiliary Lights and Red Brake Rings"
description: "How I added switch-controlled white rear lights and red brake rings to my 2008 Toyota Sequoia Limited, using 45 mm bumper holes and a shared dashcam power feed."
aside: true
image: "/assets/pictures/sequoia-rear-lights/finished-rear-view.jpg"
categories:
  - Cars
  - Sequoia
---

I added a pair of white auxiliary lights with red brake-light rings to the rear bumper of my 2008 Toyota Sequoia Limited. The white centers have a cabin switch, while the red rings connect to the existing brake-light wiring. I also used the front power connection to hardwire my dashcam while I had the interior apart.

<!-- more -->

<style>
.article--post, .article--post h1, .article--post h2, .article--post h3,
.article--post strong, .article--post b, .article--post th,
.article--post figcaption, .article--post a { font-weight: 400; }
</style>

{% include figure.html image="/assets/pictures/sequoia-rear-lights/finished-rear-view.jpg" caption="The finished installation on my 2008 Sequoia Limited, with a light in each former rear reflector location." width="900" %}

## The idea and the video I followed

I followed David Gatto's [Second Gen Sequoia Reverse Light/Brake Light Mod](https://www.youtube.com/watch?v=X5zOzsGYbEg). His New Jersey truck had rusted reflector hardware that he could not unscrew. Mine has spent its whole life in the South, so the reflector screws came out easily. With the reflectors removed, I used a 45 mm hole saw to make the openings for the lights in the bumper. That difference made this part of my install easier.

Although these are often called reverse lights, my white-light power comes through a cabin switch. This write-up does not describe a connection to the factory reverse-light signal. The red rings use a separate connection to the stop-light circuit.

This documents my 2008 Limited install. I expect the general idea to carry over to other second-generation Sequoias, but reflector access, switch fit, fuse positions, and wiring need to be checked on the specific vehicle. The fuse reference linked below covers 2008–2017; it does not verify every second-generation model year.

## Parts and tools

These are the product links I used. Check the selected variant when ordering, especially the red-ring lights and the switch size.

- [iJDMTOY Toyota-style four-pole push-button switch](https://www.amazon.com/dp/B06XC43SZ6) — cabin control with an illuminated backlight.
- [Weewooday 12V/24V-to-5V USB converter](https://www.amazon.com/dp/B08RBWX2GL) — hardwired USB power for the dashcam.
- [T-tap / quick-splice connector kit](https://www.amazon.com/dp/B0D8LFJ8JH) — connections to the brake-light wire on each side.
- [Round white lights with red halo rings](https://www.amazon.com/dp/B0BPY5G466) — white auxiliary lights with separate red brake rings.
- [Nilight add-a-circuit fuse-tap assortment](https://www.amazon.com/dp/B08QJHXRN6) — connections at the cabin fuse panel.
- 18 AWG Dorman automotive wire from the auto-parts store — wire extensions through the vehicle.
- 7.5 A accessory fuse for the shared LED/USB branch and a 3 A accessory fuse for the switch backlight.

The main tools are a drill and 45 mm hole saw, tools for the reflector screws and trim, wire strippers/crimpers, and a multimeter. Have appropriate terminals, wire protection, and sealing materials ready for the connections and body pass-throughs you use.

## 1. Unscrew the reflectors and make the openings

I was able to unscrew and remove the rear bumper reflectors, then use a 45 mm hole saw through the bumper where the reflectors had been. I did not drill through the reflectors. This was the main difference between my install and the video.

Before cutting, measure your actual light body and check clearance behind the proposed opening. The advertised face diameter is not necessarily the required hole size. Clean up the cut edge and test-fit the light before completing the mounting.

My lights are friction-fit: the hole is slightly smaller than the part of the light that fits into it, which holds the light in place. Test the fit with your actual lights and check that they cannot work loose. This describes the retention method I used; a tight fit alone does not establish a watertight seal.

{% include figure.html image="/assets/pictures/sequoia-rear-lights/finished-light-closeup.jpg" caption="Close-up of the white center and red ring friction-fit into the bumper at a former reflector location." width="900" %}

{% include figure.html image="/assets/pictures/sequoia-rear-lights/light-wiring.jpg" caption="A light and its extended wiring during the installation, beside the open reflector location." width="700" %}

## 2. Understand the separate electrical paths

I kept the white centers, red rings, and switch backlight on separate feeds. The white lights run directly through the cabin switch, with no added relay. Here is the functional layout; use the instructions supplied with your actual switch for its pinout.

- Fuse 31 / CIG supplies the cabin switch and a branch to the USB converter through the added 7.5 A accessory fuse.
- The switch output runs rearward and tees into a branch for each white center.
- Fuse 24 / TAIL supplies the switch backlight through the added 3 A accessory fuse.
- Each red ring receives its brake signal from a T-tap on that side's stop-light wire.
- The switch and USB converter share a ground under the dashboard. In each rear compartment, the white center and red ring share a chassis ground on that side.

{% include figure.html image="/assets/pictures/sequoia-rear-lights/wiring-overview.svg" caption="Wiring overview redrawn from my rough sketch. Each white LED and red brake ring has a separate power feed and shares a chassis ground with the other light on its side. Black lines show grounds; other line colors distinguish functions, not installed wire colors. Use the diagram supplied with your switch for its pinout." width="1000" %}

I used pages 2–5 of this [2008–2017 Sequoia fuse reference](https://drive.google.com/file/d/1lFpFRA5w9d61iEX2jy3cZTcwpuHn2kzW/view). Page 2 locates the passenger-compartment panel under the left side of the dashboard. Page 4 lists 24 / TAIL, and page 5 lists 31 / CIG. Both are listed with 15 A factory fuses; those are separate from my 7.5 A and 3 A accessory fuses. The engine-compartment section starts at the bottom of page 5, so use the passenger-compartment diagram for this install.

I used the position-31 tap as the constant-power source in my setup. The fuse table identifies the circuit but does not establish key-off power. Verify the actual tapped slot with a meter, including with the key removed, before relying on it for parked lighting or dashcam use.

Before making connections, verify the intended feeds with a meter, then disconnect battery power following the vehicle's service procedure. Check the combined LED/USB load, wire length, fuse-tap rating, and the switch's DC load rating before copying the circuit. My 18 AWG wire and accessory fuse values describe this install. If your lighting load exceeds the switch's rating, use a properly fused relay circuit designed for that load.

## 3. Run the white-light feed to the rear

From the cabin switch, I ran a wire toward the rear of the Sequoia and teed it to feed both white centers. Each light receives a branch of the switched feed; the lights are not wired in series.

The photos show the interior trim lifted to access the sill wiring route. Secure the added wire so that trim clips, seat hardware, and sharp edges cannot pinch it. Protect any wire that passes through sheet metal, and keep wiring clear of pedals and airbag components.

{% include figure.html image="/assets/pictures/sequoia-rear-lights/front-footwell-routing.jpg" caption="Front footwell and door-sill access with the trim removed during wiring." width="700" %}

{% include figure.html image="/assets/pictures/sequoia-rear-lights/door-sill-routing.jpg" caption="The exposed sill route alongside the seats." width="700" %}

{% include figure.html image="/assets/pictures/sequoia-rear-lights/rear-sill-routing.jpg" caption="Wiring along the rear sill while the trim was off." width="700" %}

At the rear, I passed the wires up through the bumper, behind the rear hatch weather seal, and under the interior plastics into the compartments behind the tail lights. I brought the grounds for both the white centers and the red rings inside on each side and connected them to ground there. Check for a solid chassis-ground connection rather than assuming any nearby screw provides one.

The photos show the access route during the work. Before reassembling, make sure the wiring is protected, the hatch seal sits correctly, and closing the hatch does not pinch the wires or create a water path into the cargo area.

{% include figure.html image="/assets/pictures/sequoia-rear-lights/rear-cargo-ground-area.jpg" caption="Rear cargo trim opened for access to the wiring and grounding area. This is an installation-progress photo." width="700" %}

## 4. Connect each red ring to its brake-light feed

For each side, I pulled the brake-light bulb/socket out to access its wiring. I used a vampire-style T-tap on the red brake-light wire and ran that new branch down to the red ring on the corresponding light.

The [stop-light wiring reference I used](https://drive.google.com/file/d/16qAfQvpO-L8TMgmK6Up3OirG9nhezesi/view) shows the red R wire at terminal 3 / STP of O21 (left rear combination lamp) and O20 (right rear combination lamp). That is the stop-light feed, rather than the tail/running-light feed. Match the connector and verify its behavior on your truck before tapping it; wire color alone is not enough.

{% include figure.html image="/assets/pictures/sequoia-rear-lights/brake-wire-tap.jpg" caption="Brake-light bulb/socket removed, with the added branch connected using a T-tap during the install." width="700" %}

Choose a connector that fits the actual wire sizes. The linked T-taps describe what I used; do not assume an exposed splice is weather-sealed. Protect connections from moisture and strain before putting the trim back.

## 5. Wire the cabin switch and its backlight

I tapped 31 / CIG for the main switch/USB supply, using a 7.5 A accessory fuse for that shared branch. The switch output runs directly to the white centers; I did not add a relay. I tapped 24 / TAIL with a 3 A accessory fuse for the switch backlight, so it comes on with the headlights. The switch ground goes to a ground point under the dashboard.

{% include figure.html image="/assets/pictures/sequoia-rear-lights/switch-connections.jpg" caption="The back of the cabin switch panel while the new switch wiring was being connected." width="700" %}

Use the wiring diagram supplied with the actual switch to identify power, output, illumination, and ground. Do not assign those functions from the wire colors in my photo. Check fuse-tap orientation electrically and keep the original circuit's specified fuse separate from the accessory fuse. The original fuse rating is not the value to automatically copy for the added wiring.

{% include figure.html image="/assets/pictures/sequoia-rear-lights/cabin-fuse-taps.jpg" caption="Fuse taps in the driver-side cabin panel during installation. Use the correct fuse chart and meter checks to identify circuits and ratings." width="700" %}

## 6. Add the dashcam USB converter

While the front was apart, I spliced another wire into the accessory lead from the position-31 fuse tap to supply the USB converter. That gives the dashcam a constant-power source independently of the white-light switch. The converter's ground goes to a ground point under the dashboard along with the switch ground.

The converter steps vehicle power down to USB voltage; the dashcam connects to its USB output. Both the converter and white lights share the 7.5 A accessory fuse at the position-31 tap. My dashcam wakes on motion, which is why I wanted power available while parked. Motion wake-up is separate from low-voltage protection, so check your camera's standby draw and battery-protection features when planning a constant-power connection.

{% include figure.html image="/assets/pictures/sequoia-rear-lights/dashboard-wiring-in-progress.jpg" caption="Front wiring work with the lower dashboard and sill trim opened up." width="700" %}

## 7. Check operation before reassembling

Before reinstalling the trim, work through these checks. They are a verification checklist for the reader, rather than recorded electrical measurements from my install.

1. Confirm both white centers respond to the cabin switch and turn off when it is off. Check key-off operation because the supply is constant power.
2. With a helper, press and release the brake pedal. Confirm both red rings follow the brakes and the original brake lights still work normally.
3. Check the switch backlight with the headlights off and on, separately from the white-light output.
4. Confirm the dashcam gets USB power with the white-light switch off, and establish how its parked power use will be managed.
5. Check for unintended interaction between the white lights, brake rings, and factory lights. Inspect the mounts, protected connections, ground points, and wire route before reinstalling the trim.

## What I would carry over to the next install

The most useful difference from the video was being able to unscrew the reflectors and use a 45 mm hole saw for the light openings. Running one white-light feed rearward and splitting it at the back also kept the layout straightforward, while each red ring picked up its brake signal locally. Adding the dashcam converter at the same time let me use the front access I already had open.

The finished photos above show how the lights sit in the bumper. The wiring-progress photos show the trim access and connection areas that helped get everything routed from the dashboard to the back of the truck.
