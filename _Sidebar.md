import React from 'react';

const Sidebar = () => {
    return (
        <div className="sidebar">
            <div className="profile-section">
                <img src="profile-pic-url" alt="Profile" />
                <h2>John Doe</h2>
            </div>
            <div className="transactions-section">
                <h3>Recent Transactions</h3>
                <ul>
                    <li>Transaction 1</li>
                    <li>Transaction 2</li>
                    <li>Transaction 3</li>
                </ul>
            </div>
            <div className="payment-options">
                <h3>Payment Options</h3>
                <button>Pay with Pi</button>
            </div>
            <div className="settings">
                <h3>Settings</h3>
                <button>Account Settings</button>
            </div>
        </div>
    );
};

export default Sidebar;


import React from 'react';

const Sidebar = ({ profilePic, userName, transactions, onPay, onSettings }) => {
    return (
        <div className="sidebar">
            <div className="profile-section">
                <img src={profilePic} alt="Profile" />
                <h2>{userName}</h2>
            </div>
            <div className="transactions-section">
                <h3>Recent Transactions</h3>
                <ul>
                    {transactions.map((transaction, index) => (
                        <li key={index}>{transaction}</li>
                    ))}
                </ul>
            </div>
            <div className="payment-options">
                <h3>Payment Options</h3>
                <button onClick={onPay}>Pay with Pi</button>
            </div>
            <div className="settings">
                <h3>Settings</h3>
                <button onClick={onSettings}>Account Settings</button>
            </div>
        </div>
    );
};

export default Sidebar;
import React from 'react';
import PropTypes from 'prop-types';

const Sidebar = React.memo(({ profilePic, userName, transactions, onPay, onSettings }) => {
    return (
        <div className="sidebar">
            <div className="profile-section">
                <img src={profilePic} alt="Profile" />
                <h2>{userName}</h2>
            </div>
            <div className="transactions-section">
                <h3>Recent Transactions</h3>
                <ul>
                    {transactions.map((transaction, index) => (
                        <li key={index}>{transaction}</li>
                    ))}
                </ul>
            </div>
            <div className="payment-options">
                <h3>Payment Options</h3>
                <button onClick={onPay}>Pay with Pi</button>
            </div>
            <div className="settings">
                <h3>Settings</h3>
                <button onClick={onSettings}>Account Settings</button>
            </div>
        </div>
    );
});

Sidebar.propTypes = {
    profilePic: PropTypes.string.isRequired,
    userName: PropTypes.string.isRequired,
    transactions: PropTypes.arrayOf(PropTypes.string).isRequired,
    onPay: PropTypes.func.isRequired,
    onSettings: PropTypes.func.isRequired,
};

export default Sidebar;