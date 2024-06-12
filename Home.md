# Introduction

Welcome!

If you are here, it means you are interested in performing image analysis on O2 with the data you've acquired. We have prepared installers specifically for HMS O2 users, featuring heavily utilized image analysis tools. Our goal is to simplify your workflow as much as possible.

To alleviate the hassle of complex installation processes, we have developed bash scripts that manage all necessary dependencies behind the scenes. Installation is straightforward: simply log into O2 and run a single command to install the software you need. After installation, the script generates an executable desktop file for easy software launching. A key advantage of our system is its persistence—any installations or modifications, such as plugins you add, will remain in your local directory even after you log out.

We hope these tools prove useful and significantly enhance both your image analysis capabilities and your scientific discoveries!

---

# Currently Available Softwares

- Fiji / ImageJ
- QuPath 0.5.1
- Cellpose 3.0
- Napari
- Ilastik
- Plantseg

<p float="left">
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/fiji.png" width="100" />
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/qupath.png" width="100" />
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/cellpose3.png" width="100" />
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/napari.png" width="100" />
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/ilastik.png" width="100" />
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/plantseg.png" width="100" />
</p>

*If you have a software request, please feel free to ![contact us](#contact-us).*


---

# Installation

## Login to a compute node

1. Use the instructions below to log in to a login node:
    1. **Using terminal on local computer:** You can find a comprehensive instructions provided by RC here on how to use a terminal to SSH into a login node. Depending on the operating system on your laptop, you may need to perform different steps.
    2. **Using a browser** *(Chrome recommended)*: Alternatively, you can also go to [this link](https://o2portal.rc.hms.harvard.edu/pun/sys/shell/ssh/o2.hms.harvard.edu) to login to an O2 shell via browser. Detailed instructions are provided [here](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/2234581082/Open+an+O2+command+line+terminal).
2. Once you log in, run the following command to request compute access:

```bash
srun --pty -p interactive -t 0-4:00 --mem 16g bash
```

## Run Installers

<details>
<summary style="display: flex; align-items: center; font-size: 1.5em; font-weight: bold;">
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/fiji.png" width="2%" style="margin-right: 10px;" alt="Fiji Logo"/>Fiji / ImageJ
  </summary>


#### To **install**:
```bash
/n/app/bias/fiji-imagej/fiji-imagej.sh -i 
or
/n/app/bias/fiji-imagej/fiji-imagej.sh --install
```

#### To **uninstall**:
```bash
/n/app/bias/fiji-imagej/fiji-imagej.sh -u
or
/n/app/bias/fiji-imagej/fiji-imagej.sh --uninstall
```

#### For **help**:
```bash
/n/app/bias/fiji-imagej/fiji-imagej.sh -h
or
/n/app/bias/fiji-imagej/fiji-imagej.sh --help
```
</details>

<details>
<summary style="display: flex; align-items: center; font-size: 1.5em; font-weight: bold;">
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/qupath.png" width="2%" style="margin-right: 10px;" alt="QuPath Logo"/>QuPath
  </summary>


#### To **install**:
```bash
/n/app/bias/qupath/qupath.sh -i 
or
/n/app/bias/qupath/qupath.sh --install
```

#### To **uninstall**:
```bash
/n/app/bias/qupath/qupath.sh -u
or
/n/app/bias/qupath/qupath.sh --uninstall
```

#### For **help**:
```bash
/n/app/bias/qupath/qupath.sh -h
or
/n/app/bias/qupath/qupath.sh --help
```
</details>

<details>
<summary style="display: flex; align-items: center; font-size: 1.5em; font-weight: bold;">
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/cellpose3.png" width="2%" style="margin-right: 10px;" alt="CellPose Logo"/>CellPose 3.0
  </summary>


#### To **install**:
```bash
/n/app/bias/cellpose/cellpose3.sh -i 
or
/n/app/bias/cellpose/cellpose3.sh --install
```

#### To **uninstall**:
```bash
/n/app/bias/cellpose/cellpose3.sh -u
or
/n/app/bias/cellpose/cellpose3.sh --uninstall
```

#### For **help**:
```bash
/n/app/bias/cellpose/cellpose3.sh -h
or
/n/app/bias/cellpose/cellpose3.sh --help
```
</details>

<details>
<summary style="display: flex; align-items: center; font-size: 1.5em; font-weight: bold;">
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/napari.png" width="2%" style="margin-right: 10px;" alt="Napari Logo"/>Napari
  </summary>


#### To **install**:
```bash
/n/app/bias/napari/napari.sh -i
or
/n/app/bias/napari/napari.sh --install
```

#### To **uninstall**:
```bash
/n/app/bias/napari/napari.sh -u
or
/n/app/bias/napari/napari.sh --uninstall
```

#### For **help**:
```bash
/n/app/bias/napari/napari.sh -h
or
/n/app/bias/napari/napari.sh --help
```
</details>

<details>
<summary style="display: flex; align-items: center; font-size: 1.5em; font-weight: bold;">
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/ilastik.png" width="2%" style="margin-right: 10px;" alt="Ilastik Logo"/>Ilastik
  </summary>


#### To **install**:
```bash
/n/app/bias/ilastik/ilastik-1.4.0.sh -i
or
/n/app/bias/ilastik/ilastik-1.4.0.sh --install
```

#### To **uninstall**:
```bash
/n/app/bias/ilastik/ilastik-1.4.0.sh -u
or
/n/app/bias/ilastik/ilastik-1.4.0.sh --uninstall
```

#### For **help**:
```bash
/n/app/bias/ilastik/ilastik-1.4.0.sh -h
or
/n/app/bias/ilastik/ilastik-1.4.0.sh --help
```
</details>

<details>
<summary style="display: flex; align-items: center; font-size: 1.5em; font-weight: bold;">
    <img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/plantseg.png" width="2%" style="margin-right: 10px;" alt="PlantSeg Logo"/>PlantSeg
  </summary>


#### To **install**:
```bash
/n/app/bias/plantseg/plantseg.sh -i
or
/n/app/bias/plantseg/plantseg.sh --install
```

#### To **uninstall**:
```bash
/n/app/bias/plantseg/plantseg.sh -u
or
/n/app/bias/plantseg/plantseg.sh --uninstall
```

#### For **help**:
```bash
/n/app/bias/plantseg/plantseg.sh -h
or
/n/app/bias/plantseg/plantseg.sh --help
```
</details>

---

## Test and Use

Once the installation is complete, you can verify that everything is set up correctly by logging into [Desktop Mate](https://o2portal.rc.hms.harvard.edu/pun/sys/dashboard/batch_connect/sys/RC_desktop_mate/session_contexts/new). If you're unsure how to do this, please refer to this [HMS RC guide on logging into Desktop Mate](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/2235006977/How+to+use+HMS+RC+Desktop+App). We recommend using **at least 16GB of memory** for optimal performance. If you're working with larger images or tasks that require more resources, please allocate additional memory as necessary.

Upon logging in, you'll find an icon on your desktop displaying the software’s logo and name. To launch the software, simply double-click this icon. The software is permanently installed on our Desktop Mate environment, meaning you only need to install it once. It will remain available for future sessions, just like software installed on your local computer.

When you're finished using the software, you can log out. The next time you need it, just log back in, and it will be ready to use again.

---

# FAQ
<div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;">
  <details>
    <summary><strong>How does the installation work?</strong></summary>
    <p>The bash scripts handle the installation of various bioimage analysis tools differently. For Fiji, QuPath, and Ilastik, it downloads the compressed files, extracts them into the Documents folder, and creates an executable on your Desktop. For Cellpose, PlantSeg, and Napari, the process is a bit more nuanced. The script sets up separate conda environments for each, installs the required packages, and then creates a dedicated folder in the Documents directory. It writes a Bash script in this folder that, when executed, activates the corresponding environment and launches the software. Finally, it generates an executable file on the Desktop for easy access.</p>
  </details>

  <details>
    <summary><strong>How do I use data stored on our lab’s shared drive?</strong></summary>
    <p>To access any data that’s on O2 (individual scratch, shared scratch, shared group folder, etc.), you first need to click on the checkboxes when you request Desktop Mate to access the storage. You can then go to Open folder → Computer → / → n</p>
    <p>Once you go to n, you will see all the folders. Next, you can follow the path trail to your folder.</p>
  </details>

  <details>
    <summary><strong>Where are the installation files stored?</strong></summary>
    <p>The installation files are stored inside the Documents folder.</p>
  </details>

  <details>
    <summary><strong>Can I use QuPath headlessly?</strong></summary>
    <p>Yes! QuPath has instructions on how to use it headlessly on <a href="https://qupath.readthedocs.io/en/stable/docs/advanced/command_line.html#">this FAQ page</a>. Specific subcommands can be found in <a href="https://qupath.readthedocs.io/en/stable/docs/advanced/command_line.html#">this sub-section</a>. For O2 specific installation, the QuPath executable file can be found at <em>~/Documents/QuPath/bin</em></p>
  </details>

  <details>
    <summary><strong>Does QuPath use GPU?</strong></summary>
    <p>By default, QuPath <strong>does not</strong> use GPU and only StarDist can take advantage of GPU access right now. You can find more information regarding that <a href="https://qupath.readthedocs.io/en/stable/docs/deep/gpu.html">here</a>.</p>
  </details>

  <details>
    <summary><strong>Can I use CellPose headlessly?</strong></summary>
    <p>Yes! You can find necessary information regarding that <a href="https://cellpose.readthedocs.io/en/latest/command.html">here</a>. For the CellPose executable, you will need to activate the CellPose environment first. You can do that using the following commands:</p>
    <pre style="background-color: #e0e0e0; padding: 10px; border-radius: 5px;"><code>module purge
module load miniconda3/23.1.0
source activate cellpose
    </code></pre>
  </details>
</div>

---

# Contact us

<aside style="background-color: #f0f0f0; padding: 10px; border-radius: 5px; display: flex; align-items: center;">
    <a href="mailto:iac@hms.harvard.edu" style="font-size: 1.2em;">iac@hms.harvard.edu</a>
</aside>

---

# Funding
### This project is funded and supported by:
<p float="left">
<img src="https://github.com/HMS-IAC/DIOS/blob/04d0c23528b17abdb12a381800dd84e73dc2cd95/assets/logos/hms-ccb.png" width="50%" style="margin-right: 10px;" alt="Funding logo"/>
</p>