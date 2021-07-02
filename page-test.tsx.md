import {Button, Text} from "@chakra-ui/react";
import firebase from "../utils/client";
import Header from "../components/header";
import {Footer} from "../components/Footer";
import Web3 from 'web3';
import { useEffect } from "react";
import { initWeb3 } from "../utils/web3";
import SmartContract from "../../../prescurity_blockchain/prescurity-blockchain/build/contracts/Prescurity.json";
import { useState } from "react";

type NetworkType = {events: any, address: string, links: any, transactionHash: string}

const Index = () => {
    const [connected, setConnected] = useState(false);
    const [web, setWeb] = useState<undefined|Web3>(null);
    const [contrat, setContrat] = useState(null);
    const [contractId, setContractId] = useState(null);
    useEffect(() => {
        const getBlockchain = async () => {
            const [web3,contract] = await initWeb3().catch(error => {
                const m = "Canno't connect to ethereum";
                console.error(m);
                throw new Error(m)
            });
            const networkId = await web3.eth.net.getId();
            const network = SmartContract.networks[networkId];
            const accounts = await web3.eth.getAccounts();
            console.log(`User account: ${accounts[0]}`)
            //@ts-ignore
            // console.log(web.currentProvider.selectedAddress);
            //@ts-ignore
            console.info(contract);
            console.info(await contract.methods);
            setWeb(web3);
            setContrat(contract);
            /*
            const response = await contract.methods.get_user_type().call({from: accounts[0]});
            console.log(response);
            const response2 = await contract.methods.add_doctor("0x9C2E00dc412974FAf777866baE67e686A727D11a","Henry","Chirurgien").send({from: accounts[0]});
            console.log(response2);
            const response3 = await contract.methods.add_patient(281129375779184,"0x1E4f382788B7f18EC01abF1eb02C7e1aEA6f3854").send({from: accounts[0]});
            console.log(response3);
            
            const amountToSend = web3.utils.toWei("3", "ether");
            const response2 = await contract.methods.add_prescription(amountToSend,281129375779184,"Doliprane", "Mal de tête", "2 fois par jour").send({from: accounts[0]});
            console.log(response2);
            const response3 = await contract.methods.pay_prescription(response2.id).send({from: accounts[0], value: amountToSend});
            console.log(response3);
            */
            return web3;
        }
        getBlockchain().then(async (web: Web3) => {
        });
    },[])
    const setDocPatient = async () => {
        const accounts = await web.eth.getAccounts();
        const response2 = await contrat.methods.add_doctor("0x13e0047899E6A03ECA76106D8CBCB28Dac463544","Henry","Chirurgien").send({from: accounts[0]});
        console.log(response2);
        const response3 = await contrat.methods.add_patient(281129375779184,"0x9606931CFc40352Fe243e5c304fef7f6965Af472").send({from: accounts[0]});
        console.log(response3);
    }
    const addPrescription = async () => {
        const accounts = await web.eth.getAccounts();
        const amountToSend = web.utils.toWei("1", "ether");
        const response2 = await contrat.methods.addPrescription(amountToSend,281129375779184,"dolijo", "Mal de tête", "2 fois par jour").send({from: accounts[0]});
        console.log(response2.events.Consultation.returnValues);
        console.log(response2.events.Consultation.returnValues[0].id);
        setContractId(response2.events.Consultation.returnValues[0].id);
    }
    const payPrescription = async () => {
        const accounts = await web.eth.getAccounts();
        const amountToSend = web.utils.toWei("1", "ether");
        const response3 = await contrat.methods.payPrescription(parseInt(contractId)).send({from: accounts[0], value: amountToSend});
        console.log(response3);
    }

    const claimPrescription = async()=>{
        const accounts = await web.eth.getAccounts();
        const response4 = await contrat.methods.claimPrescription(parseInt(contractId)).send({from: accounts[0]});
        console.log(response4);
    }

    const showPrescriptionPatient = async()=>{
        const accounts=await web.eth.getAccounts();
        const response5=await contrat.methods.showPrescriptionPatient(281129375779184).call({ gas: 200000 });
        console.log(response5);
    }
    const getPrescription = async()=>{
        const accounts=await web.eth.getAccounts();
        const response2=await contrat.methods.getPrescription.call(1, { gas: 200000 });
        console.log(response2);
    }
    return (
        <>
        <Header/>
            <Button onClick={setDocPatient}>Set doc & patient</Button>
            <Button onClick={addPrescription}>Add pres</Button>
            <Button onClick={payPrescription}>Pay pres</Button>
            <Button onClick={claimPrescription}>Claim Prescription</Button>
            <Button onClick={showPrescriptionPatient}>show Prescription Patient</Button>
            <Button onClick={getPrescription}>get prescription</Button>
        <Footer/>
        </>


    );
};

export default Index;
