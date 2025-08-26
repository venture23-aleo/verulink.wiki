
METRIC NAME | LABELS | RENAMED LABEL | REMARKS | VALUE
-- | -- | -- | -- | --
Instance Label |   |   |   | instance=dev/prod/stage
packet_received | {"attestor_name", "client_name", "destiantion_chain"} | {"attestor_name", "source_chain", "destination_chain"} | Total packet received | Counter
packet_delivered | {"attestor_name", "source_chain", "destination_chain"} |   | Total packet delivered | Counter
packet_hashed_and_signed | {"attestor_name", "source_chain", "destination_chain"} |   | Total packet hash and signed | Counter
chainservice_health | {"attestor_name", "client_name"} |   | Shows the chainservice health | 0 -> Down, 1 -> Up
db_service_health | {"attestor_name"} |   | Shows the connection with db service | 0 -> Down, 1 -> Up
signing_service_health | {"attestor_name"} |   | Shows the connection with signing service | 0 -> Down, 1 -> Up
attestor_version_info | {"attestor_name", "version"} |   | Show the version of the attestor | 1
processed_sequence_no | {"attestor_name", "source_chain", "destination_chain"} |   | Displays the stored sequence no of the service | packet_sequence_no
start_sequence_no | {"attestor_name", "source_chain", "destination_chain"} |   | Display the sequence no from where the service started | packet_sequence_no
instant_packet_received | {"attestor_name", "source_chain", "destination_chain"} |   | Packets received with predicate signature and will be delivered instantly | Counter