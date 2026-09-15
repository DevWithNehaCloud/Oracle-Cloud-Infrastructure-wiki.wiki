


### python script

~~~
import oci
import csv

# OCI authentication
config = oci.config.from_file()

identity = oci.identity.IdentityClient(config)
compute = oci.core.ComputeClient(config)
virtual_network = oci.core.VirtualNetworkClient(config)

tenancy_id = config["tenancy"]

# Get all compartments
compartments = [
    tenancy_id
]

compartment_response = oci.pagination.list_call_get_all_results(
    identity.list_compartments,
    tenancy_id,
    compartment_id_in_subtree=True,
    access_level="ANY"
)

for compartment in compartment_response.data:
    if compartment.lifecycle_state == "ACTIVE":
        compartments.append(compartment.id)

print(f"Total compartments scanned: {len(compartments)}")

# CSV file
csv_file = "oci_compute_inventory.csv"

rows = []

total_instances = 0
public_instances = 0
private_instances = 0

for compartment_id in compartments:

    # Get compartment name
    if compartment_id == tenancy_id:
        compartment_name = "Tenancy Root"
    else:
        compartment = identity.get_compartment(compartment_id).data
        compartment_name = compartment.name

    # Get all instances
    instances = oci.pagination.list_call_get_all_results(
        compute.list_instances,
        compartment_id
    ).data

    for instance in instances:

        if instance.lifecycle_state != "RUNNING":
            continue

        total_instances += 1

        public_ip = ""
        private_ip = ""

        # Get VNIC attachments for the instance
        vnic_attachments = oci.pagination.list_call_get_all_results(
            compute.list_vnic_attachments,
            compartment_id,
            instance_id=instance.id
        ).data

        for attachment in vnic_attachments:

            vnic = virtual_network.get_vnic(
                attachment.vnic_id
            ).data

            private_ip = vnic.private_ip

            if vnic.public_ip:
                public_ip = vnic.public_ip
                break

        if public_ip:
            access_type = "Public"
            public_instances += 1
        else:
            access_type = "Private"
            private_instances += 1

        rows.append([
            compartment_name,
            instance.display_name,
            instance.lifecycle_state,
            access_type,
            private_ip,
            public_ip
        ])


# Write CSV
with open(csv_file, "w", newline="", encoding="utf-8") as file:

    writer = csv.writer(file)

    writer.writerow([
        "Compartment",
        "Instance Name",
        "Status",
        "Access Type",
        "Private IP",
        "Public IP"
    ])

    writer.writerows(rows)


print("\n===== OCI COMPUTE INVENTORY =====")
print(f"Total Running Instances : {total_instances}")
print(f"Public Instances        : {public_instances}")
print(f"Private Instances       : {private_instances}")
print(f"CSV Report              : {csv_file}")
~~~


### open code editor in OCI console and create a file inventory.py, paste the above script and save this

Now open in integrated terminal and run the script

~~~
python --version
~~~

<img width="507" height="65" alt="image" src="https://github.com/user-attachments/assets/04bfb80a-5429-47e5-a39f-51c789902aea" />

~~~
python inventory.py
~~~

<img width="755" height="201" alt="image" src="https://github.com/user-attachments/assets/c7b3e06d-6573-47a3-b326-25ce6627b163" />

### this script has also generated the csv download it.

<img width="680" height="152" alt="image" src="https://github.com/user-attachments/assets/c47e2dcf-7bb9-4ca6-bbf0-be635df260c8" />

<img width="707" height="241" alt="image" src="https://github.com/user-attachments/assets/aaf22a5c-8917-4c94-b026-ff899ef8e4f1" />

<img width="985" height="495" alt="image" src="https://github.com/user-attachments/assets/6a7efe80-3fbe-4789-86cf-07474b9d7115" />




