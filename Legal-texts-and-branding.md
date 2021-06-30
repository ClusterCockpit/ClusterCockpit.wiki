## Adoption of legal texts

The ClusterCockpit footer has two links for imprint and privacy statements. There are placeholder texts tailored to German law requirements. You either can adopt those templates or replace those files altogether.

File locations:
* Imprint: `./templates/default/imprint.html.twig`
* Privacy: `./templates/default/privacy.html.twig`

The footer itself is defined at `./templates/base.html.twig`. You can remove or add more entries there.

## Branding

The ClusterCockpit navigation bar show two logos:
* NHR@FAU as a placeholder
* ClusterCockpit Logo

You can replace the institution logo by placing your logo in `./public/img/logo.png`. The size should be around 215x65 pixels.
Again you can alter the look of the navigation bar in the base template `./templates/base.html.twig`.